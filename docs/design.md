# Tessellate: design

| | |
|---|---|
| **Status** | Draft |
| **Author** | Shashi Prakash |
| **Date** | 2026-11-30 |
| **Supersedes** | The 2026-08-09 "autonomous network fabric" design (SONiC CONFIG_DB as the actuator) |

---

## 1. Summary

Tessellate is a closed control loop over a small fleet of Linux nodes that run a packet data plane written for
this project (XDP and eBPF in C, plus a Rust pipeline on AF_XDP).

An **untrusted proposer**, usually an LLM, watches telemetry from the data plane and proposes changes to how
packets are handled. Every change passes a gate that covers its whole life:

1. **Before:** Z3 verifies the change against safety invariants, using the same compiled tables the data
   plane will execute.
2. **During:** a Raft-replicated rollout plan applies the change so that each packet is handled by exactly
   one configuration version from end to end, even while some nodes have switched and others have not.
3. **After:** eBPF monitors check the invariants on live packets. If one breaks, or the canary does worse
   than the baseline, the change rolls back automatically.

> AI proposes, Z3 verifies, consensus commits, the data plane attests.

The name comes from the data plane's design. Each network function (DDoS mitigation, L4 load balancing,
stateful firewall, per-tenant routing over tunnels) is a *tile* in one shared pipeline:

- **No gaps:** every packet gets exactly one verdict.
- **No overlaps:** two functions never disagree about the same packet.
- **No node out of sync:** every node converges on the same configuration version.

---

## 2. Problem

### 2.1 The question

> Can an untrusted agent, such as an LLM, be allowed to change a live, multi-node packet data plane in
> response to what it observes, without ever leaving the network less safe than it was before the change?

Autonomous changes to network policy already exist in production. Cloudflare has described DDoS rules that
are generated automatically and pushed to its edge without a human in the loop. Those generators are narrow
and deterministic. An LLM can respond to situations nobody wrote a rule for, but its output is open-ended,
nondeterministic, and can be manipulated. Tessellate asks what has to be true for such a proposer to be safe.

### 2.2 Why checking the proposal is not enough

The 2026-08-09 design had a gap: Z3 verified a policy, and Raft kept the policy identical across nodes.
That leaves three problems unsolved.

1. **Transitions are not verified.** Raft guarantees that all nodes agree on a log. It does not guarantee
   that they apply it at the same moment. During a rollout, some nodes run version N and others N+1, and
   loops, blackholes and security holes appear in that mixed state. Verifying only the final state misses
   the dangerous part.
2. **"Verified" does not mean "what the data plane does".** Z3 reasons about a model, and the data plane
   can still disagree with it. SONiC's orchagent, for example, can treat a failed SAI call as done, so the
   control plane believes one thing while the chip does another. Facebook's 4 October 2021 outage got past
   an audit tool that had a bug. Something has to check the data plane's actual behaviour after a change.
3. **Closing the loop creates new failure modes.**
   - **Oscillation:** telemetry triggers a change, the change alters the telemetry, and policy flaps.
   - **Telemetry poisoning:** an attacker can craft traffic so the proposer suggests something harmful,
     such as blocking a legitimate customer's prefix. This is prompt injection carried in packets.

Fixing gaps 1 and 2 needs control over the data plane itself: version-stamped packets, two versions loaded
at once, and per-packet monitors. That is why Tessellate builds its own data plane on Linux instead of
writing to a switch OS.

### 2.3 Real-world grounding

| Failure in the wild | The part of Tessellate that targets it |
|---|---|
| A rule pushed everywhere at once exhausts CPU (Cloudflare, 2 July 2019) | Blast-radius checks, canary rollout, live health gates |
| A bad change passes a buggy audit tool (Facebook, 4 October 2021) | Verification on the executed tables, plus runtime monitors that don't trust the verifier |
| The control plane and the data plane disagree (SONiC orchagent and SAI) | Runtime monitors, and differential testing of the data plane against the model |
| Automated mitigation blocks legitimate traffic | Protected prefixes, blast-radius budgets, expiring autonomous rules |

---

## 3. Goals and non-goals

### Goals

Each goal is a claim backed by a reproducible demo with pass and fail criteria (Section 10.3).

| Claim | What has to be shown |
|---|---|
| **Unsafe changes are rejected** | An unsafe proposal is rejected before reaching any node. The rejection carries a concrete counterexample packet. |
| **No packet sees mixed configurations** | No packet is handled by a mix of old and new configuration during a rollout, including when the Raft leader dies mid-rollout. All nodes converge. |
| **Data-plane bugs are caught** | A data-plane bug that the model doesn't know about is caught by runtime monitors and rolled back within a measured time. |
| **Telemetry poisoning is contained** | Crafted traffic can't push through a harmful change, or its effect stays within a configured budget. |
| **The loop stays stable** | Under a sustained attack, the loop converges instead of oscillating. |
| **Backends drain without breaking connections** | A load-balancer backend can be drained or reweighted without resetting established connections. |
| **Tenants stay isolated** | Tenants with overlapping address space (both using `10.0.0.0/24`) stay isolated over GRE and IPsec, and an IPsec rekey drops no packets. |
| **Upgrades don't drop traffic** | XDP programs and the Rust pipeline can be upgraded under load without losing connection state or dropping packets, within a measured margin. |
| **AF_XDP and DPDK are compared** | A written, measured comparison of AF_XDP and DPDK as the pipeline's packet I/O. |

### Non-goals

- **Production performance figures.** The lab runs over veth on one host, so numbers are only useful for
  comparing versions and designs.
- **SONiC, ASIC programming, BGP policy synthesis.** These were removed from scope.
- **Multi-site WAN deployment, Kubernetes, CI.** The project-wide decision stands: everything runs and is
  verified locally.
- **A full IDS** such as Suricata or Snort. The firewall includes simple signature matching only.
- **A fully autonomous network.** Autonomous changes are bounded, temporary and audited by design.

---

## 4. Architecture overview

```mermaid
flowchart TB
    subgraph CP["Control plane (Go, 3 replicas, Raft)"]
        API["gRPC API"] --> COMP["Compiler: intent → rule IR → table set"]
        COMP --> GATE["Gate: Z3 invariants, blast radius, transition checks"]
        GATE --> RAFT[("Raft log: table sets, rollout plans, audit")]
        RAFT --> DRV["Rollout driver"]
    end
    PROP["Proposer (separate process)<br/>LLM or deterministic baseline"] -->|proposals only| API
    SIT["Situation builder"] --> PROP
    OPS["Operator CLI: tessctl"] --> API

    subgraph NODE["Each Tessellate node (×3)"]
        AG["Node agent (Go)<br/>prepare / activate / retire<br/>health gates, local rollback"]
        XDP["XDP ingress (C)<br/>parse, classify, stamp version,<br/>mitigate, pick owner, load-balance"]
        DP["tess-dp (Rust, AF_XDP)<br/>tunnels, stateful firewall,<br/>per-tenant routing"]
        MON["tc egress monitors (C)<br/>check invariants on live packets"]
        XDP --> DP --> MON
        AG --- XDP
        AG --- DP
        AG --- MON
    end
    DRV <-->|gRPC| AG
    AG -->|counters, samples, health| SIT
```

### Components

| Component | Language | Responsibility |
|---|---|---|
| `bpf/ingress.bpf.c` | C (eBPF) | XDP front door. Parses each packet once, classifies it by tenant and service, stamps the config version, applies mitigation rules, picks the owner node, and does L4 load balancing for VIP traffic. Records a drop reason for every drop. |
| `bpf/egress_monitor.bpf.c` | C (eBPF) | tc egress program. Checks invariants on every packet leaving the node and counts violations. |
| `tess-dp` | Rust | AF_XDP pipeline: Geneve and GRE decapsulation, IPsec, stateful firewall with conntrack, per-tenant routing, encapsulation. Packet I/O sits behind a backend interface (AF_XDP first, DPDK later). |
| `tess-agent` | Go (`cilium/ebpf`) | Node agent. Loads and pins BPF objects, applies table versions (prepare, activate, retire), evaluates health gates, rolls back locally, and exports telemetry. |
| `tess-cp` | Go (`hashicorp/raft`) | Control plane: API, compiler, gate, Raft-replicated state, rollout driver. |
| `tess-proposer` | Go | Situation builder plus the proposer: an LLM, or a deterministic baseline for comparison. Untrusted, and can only submit proposals. |
| `tessctl` | Go | Operator CLI: submit intent, pin rules, inspect versions and rollouts, approve or abort. |

---

## 5. Data plane

### 5.1 Packet path

Each packet passes through two Tessellate stages: the **ingress node**, chosen by the edge router's ECMP,
and the **owner node** for its flow. The owner holds the flow's state and is chosen by consistent hashing
over the node set, so an ECMP change upstream doesn't lose connection state.

```mermaid
sequenceDiagram
    participant R as Edge router (ECMP)
    participant I as Ingress node (XDP)
    participant O as Owner node (XDP)
    participant D as Owner node (tess-dp, Rust)
    participant B as Backend or tenant site
    R->>I: packet (VIP or tenant traffic)
    Note over I: parse once, classify (tenant, service)<br/>stamp version = active ingress version<br/>apply mitigation rules (that version)<br/>owner = Maglev(flow) over node table
    I->>O: Geneve (VNI = tenant, option = version)<br/>sent to self or to a peer
    alt VIP traffic
        Note over O: layer 4 load balancing in XDP: flow table hit,<br/>else Maglev(backends, version)
        O->>B: IP-in-IP to backend (backend replies directly)
    else Tenant traffic
        O->>D: redirect to AF_XDP socket
        Note over D: decap (GRE / ESP), conntrack + firewall (version),<br/>per-tenant route lookup, encap
        D->>B: GRE / IPsec to tenant site, or to the internet
    end
```

Design decisions:

- **The Geneve header carries tenant and version.**
  - Every packet entering the pipeline carries a Geneve header (RFC 8926): the VNI is the tenant ID, and a
    TLV option holds the config version.
  - XDP adds the header even when the owner is the local node. Every stage then reads tenant and version
    the same way, and Wireshark decodes it.
  - This avoids relying on XDP metadata surviving AF_XDP copy mode on veth. That metadata path is an
    optimization for later.
- **Load balancing happens at the owner node**, where the flow table lives:
  - an existing flow uses its recorded backend;
  - a new flow uses the Maglev table for its stamped version.
- **Two kinds of traffic.** VIP traffic stays entirely in XDP, as in Unimog and L4Drop. Tenant traffic goes
  to the Rust pipeline, as in Magic Firewall and Magic Transit.
- **Second chance when owners change.** When the node set changes, the owner table changes too. If a
  packet reaches a new owner that has no state for its flow, the new owner forwards it to the previous
  owner (Unimog-style daisy chaining) until the old state drains. Backends use the same pattern when the
  Maglev table changes.

### 5.2 XDP ingress (`bpf/ingress.bpf.c`)

- **Parsing:** Ethernet, VLAN, IPv4/IPv6 (with bounded extension-header parsing), TCP, UDP, ICMP, GRE,
  ESP, and Geneve from peer nodes.
- **Classification:** looks up `(destination prefix, port, protocol)` to find a service (VIP or tenant
  tunnel endpoint) and a tenant ID.
- **Version stamping:** a single-entry array map, `ingress_version`, holds the active version. Activating a
  version is one atomic map update.
- **Mitigation:** an ordered rule list per version with drop or rate-limit actions. Rules match on prefix
  (LPM trie), ports, protocol, TCP flags and length range.
  - Rate limiting uses per-CPU token buckets. The per-node limit is the configured value, and the control
    plane splits cluster-wide limits across nodes.
  - Every autonomous rule has an expiry, which XDP checks per packet, so it lapses even if the control
    plane is down.
- **Static fallback:** deterministic per-source and per-service limits that always apply. These are the
  fast reflex, because the proposer loop takes seconds while attacks change in milliseconds.
- **Owner selection and load balancing:** Maglev lookup tables (prime size, for example 65537) live in array maps keyed
  by version. The flow table is an LRU hash map.
- **Telemetry:**
  - per-rule and per-drop-reason counters;
  - a count-min sketch for heavy hitters;
  - 1-in-N sampled flow records over a ring buffer.
- **Verifier limits:** stages are split with tail calls if a single program gets too complex for the
  verifier.

### 5.3 Rust pipeline (`tess-dp`)

- **Packet I/O:**
  - A `PacketIo` interface with an AF_XDP backend (one worker per queue and core, RSS spreads flows) and a
    DPDK backend (Section 5.6).
  - In the lab, AF_XDP runs in copy mode on veth.
- **Stages:** a fixed graph per packet. Each stage gets the parsed headers and a context holding the tenant
  and version.
  1. Decap: Geneve, then GRE or ESP.
  2. Conntrack lookup and update: TCP state machine, UDP and ICMP pseudo-state, timeouts.
  3. Firewall rule evaluation for `(tenant, version)`.
  4. Per-tenant route lookup: an LPM trie per tenant, so overlapping prefixes are allowed.
  5. Encap, then transmit.
- **Two versions loaded at once:** rule and route tables are immutable per version and swapped through
  atomic reference-counted pointers. A worker resolves a packet's version to a table with no locks.
- **Established flows and policy changes:**
  - A new `allow` rule affects only new connections.
  - A `deny` rule flagged `revoke` also applies to established connections. Conntrack entries record the
    version that admitted them.
  - The gate checks both cases (Section 7.3).
- **Dual stack and MTU:** IPv4 and IPv6 throughout. MSS clamping on SYNs entering tunnels, and ICMP "packet
  too big" generation.
- **Packet capture:** per-tenant pcap output, enabled with a filter and capped in volume.
- **Failure behaviour:** if `tess-dp` is down, XDP finds no AF_XDP socket and **drops tenant traffic (fail
  closed)**, counting it under a dedicated drop reason. VIP traffic is unaffected.

### 5.4 Runtime monitors (`bpf/egress_monitor.bpf.c`)

These are attached with tc egress on each node's outgoing interfaces. Each check is a counter that the
agent reads:

| Monitor | What it checks on each packet |
|---|---|
| Tenant isolation | A packet tagged with tenant A only egresses towards A's tunnel endpoints or routes. |
| Protected prefixes | Packets to or from protected sets are never dropped by an autonomous rule. This is counted at XDP drop sites by rule ID. |
| Version liveness | No packet carries a retired version. |
| Blackhole | The agent compares input and output counters per destination over a time window. |

The agent evaluates health gates over sliding windows. It also compares the canary nodes with the baseline
nodes on drop rate, admitted legitimate flows and latency samples.

- **Hard violations** (isolation, protected prefixes, retired version) trigger a **local rollback** at once.
  The node switches `ingress_version` back without waiting for the control plane, then reports what it did.
- **Soft regressions** are reported to the rollout driver, which decides.

### 5.5 Tunnels and per-tenant routing

- **GRE:** tenant sites send GRE to an anycast tunnel endpoint. `tess-dp` decapsulates it and routes it in
  the tenant's table. Return traffic is encapsulated back to the tenant site.
- **IPsec, stage 1:**
  1. strongSwan negotiates SAs with IKEv2, and the kernel's xfrm terminates ESP.
  2. XDP passes ESP to the kernel.
  3. Decrypted packets on an xfrm interface are fed into the pipeline through generic-mode XDP and AF_XDP.

  This path is slower, and acceptable for this stage.
- **IPsec, stage 2 (stretch):**
  - ESP implemented in `tess-dp` with an AEAD cipher: SA database, anti-replay window, sequence numbers.
  - SAs come from static configuration first. Integrating IKEv2 key negotiation is future work.
  - **A rekey is a version transition:** old and new SAs overlap, and the gate checks there is no gap.

### 5.6 DPDK backend

- **Implementation:** DPDK is a C library, so the backend is a thin C shim (`rte_eth_rx_burst` and
  `rte_eth_tx_burst` over mempools) linked into `tess-dp` through FFI.
- **Running it:**
  - It needs hugepages on the Linux host.
  - In the lab it drives a dedicated interface with the `net_af_packet` or `net_af_xdp` PMDs, or a
    virtio-net device inside a VM.
- **What the comparison covers:**
  - DPDK owns the port, so the XDP front door doesn't run in that mode. The comparison covers the tenant
    pipeline on a dedicated interface.
  - **Hitless upgrades work differently:** port ownership and state must be handed between processes.
  - The report covers cycles per packet, latency, CPU use, debuggability, kernel coexistence and upgrade
    mechanics.

### 5.7 Hitless upgrades

| What is upgraded | Mechanism |
|---|---|
| XDP and tc programs | Maps are pinned in bpffs. The program is replaced atomically with a `bpf_link` update. Map value layouts are versioned so old and new programs can share maps. |
| `tess-dp` | 1. The new process starts. 2. The old one stops refilling its RX fill ring and passes the AF_XDP socket and UMEM file descriptors, plus a conntrack snapshot, over a Unix socket (`SCM_RIGHTS`). 3. The new process resumes RX. Packets queue in the RX ring meanwhile; **zero drops holds while the handoff finishes before the ring fills**, and the hitless-upgrade demo measures that margin. |
| `tess-agent` | Restart. The data plane keeps running on its current tables. |
| `tess-cp` | Rolling restart across Raft replicas. |

---

## 6. Configuration model

### 6.1 Three layers

```mermaid
flowchart LR
    I["Intent<br/>(constrained language,<br/>human or proposer)"] --> R["Rule IR<br/>(typed, tenant-scoped,<br/>priorities, expiry)"]
    R --> T["Table set vN<br/>(canonical, content-addressed,<br/>protobuf)"]
    T --> X["XDP maps"]
    T --> D["tess-dp tables"]
    T --> S["SMT-LIB2 encoding (Z3)"]
```

- **Intent** is the only thing a proposer can produce. Every field is validated against a schema. Initial
  actions:

  | Action | Fields |
  |---|---|
  | `mitigate` | match, `drop` or `ratelimit(pps or bps)`, expiry (required) |
  | `tenant_rule` | tenant, match, allow or deny, `revoke` flag |
  | `lb_backend` | VIP, backend, drain, weight or add |
  | `tunnel` | tenant, endpoint move |

- **Rule IR** is the typed internal form. Every rule is scoped to a tenant ID, never to IP addresses alone.
- **The table set** is what the data plane executes: compiled LPM entries, rule arrays, Maglev tables and
  route tables. It is content-addressed by hash and replicated through Raft.

**Verification runs on the table set, not on the intent.** The remaining gap is between the lookup code
(XDP and Rust) and the SMT semantics of the same tables. Differential testing closes it (Section 10.2).

### 6.2 Version lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Rejected: gate fails (counterexample)
    Proposed --> Committed: gate passes, plan written to Raft
    Committed --> Prepared: all nodes in scope loaded vN+1 next to vN
    Prepared --> CanaryActive: canary nodes stamp vN+1
    CanaryActive --> Active: health gates pass, batches activate
    CanaryActive --> RolledBack: violation or regression
    Active --> Retiring: vN no longer stamped anywhere
    Retiring --> [*]: drain timeout, vN removed
    RolledBack --> [*]
```

This is the two-phase update from Reitblatt et al. (SIGCOMM 2012):

1. **Install:** load the new version everywhere alongside the old one.
2. **Switch:** change which version the ingress nodes stamp on packets.
3. **Retire:** remove the old version once in-flight packets and timers have drained.

Because the owner node holds both versions while the change is in progress, a packet stamped vN+1 at any
ingress is processed under vN+1 everywhere it goes.

---

## 7. Control plane

### 7.1 Services

- **API (gRPC, protobuf schemas in `proto/`):**
  - `Propose`: the proposer and operators.
  - `Pin`: operator-pinned rules that must survive every change.
  - `Approve` and `Abort`.
  - `GetVersion` and `GetRollout`.
- **Proposer permissions:** the proposer's credential can call only `Propose`.
- **Compiler:** intent to rule IR to table set. Deterministic: the same inputs always produce the same hash.
- **Gate:** Section 7.3.
- **Raft FSM** (`hashicorp/raft`, 3 replicas):
  - table sets by hash;
  - rollout plans and the state of each step;
  - pinned rules;
  - an audit log of every proposal, verdict, counterexample and rollback.
- **Rollout driver:**
  - Runs on the leader.
  - Each step is idempotent and keyed by version: `Prepare(vN+1)`, `Activate(vN+1, nodes)`, `Retire(vN)`.
  - It advances only after persisting each step, so a new leader resumes from the log. The leader-kill demo tests this.

### 7.2 Situation builder and proposer

- **Situation builder:**
  - Aggregates node telemetry into structured situations, for example "UDP to VIP X at 40× baseline, 90%
    from 198.51.100.0/24, lengths 900–1100".
  - Detection is deterministic, using baselines and thresholds.
  - It emits only numbers, prefixes, ports and enumerations. **No free text taken from packets ever reaches
    the LLM.**
- **Proposer interface:** `Propose(situation, current policy summary, action vocabulary) → intent`, with
  two implementations:
  - **Deterministic baseline:** threshold rules, for example drop the top source prefix once it exceeds a
    share of traffic.
  - **LLM:** provider-independent. A local model can be used for reproducible runs, or a hosted API. Its
    output is schema-validated and retried a bounded number of times.

  A rejected proposal returns Z3's counterexample packet, so the LLM can revise its proposal.
- **Proposal limits:** caps on proposals per window, on active autonomous rules, and a minimum time
  between changes to the same scope, which damps oscillation.

### 7.3 Gate

| Check | Method | Fails when |
|---|---|---|
| Protected prefixes | Z3 | Some packet to or from a protected set is dropped or rate-limited by an autonomous rule |
| Tenant isolation | Z3 | Some packet with tenant A's ID is forwarded to tenant B's routes, tunnels or backends (by tenant ID, so overlapping prefixes work) |
| Pinned rules preserved | Z3 | Some packet's verdict under a pinned rule changes |
| Dead rules | Z3 | A new rule can never match because higher-priority rules cover it (reported, and rejected for autonomous rules) |
| Load-balancer safety | Z3 plus arithmetic | A VIP pool is empty, or healthy capacity falls below the demand estimate |
| Blast radius | Sampled replay | More than a set budget of sampled legitimate flows (recent window) would newly be dropped or limited |
| Change scope | Arithmetic | Too many rules changed, or too wide a prefix, for an autonomous change |
| Cross-version: conntrack carryover | Z3 | A connection admitted under vN and continued under vN+1 violates a vN+1 invariant that `revoke` should enforce |
| Cross-version: owner and backend remap | Z3 plus table diff | An established flow would be reassigned without second-chance forwarding |
| Cross-version: rate budgets | Arithmetic | The cluster-wide rate allowance is exceeded while some nodes are on vN and others on vN+1 |

**SMT encoding (QF_BV, SMT-LIB2 piped to the `z3` binary):**
- **Packet fields as bit-vectors:** tenant (24 bits), IPv4 (32) or IPv6 (128) addresses, ports (16),
  protocol (8), TCP flags (8), length (16).
- **Rule semantics:**
  - Prefix matches are mask comparisons and port ranges are unsigned comparisons.
  - First-match semantics are a nested `ite` chain that gives a verdict function.
- **Checking an invariant:** assert its negation. `sat` produces a counterexample packet, and `unsat` means
  the invariant holds.

**Why the per-packet transition problem stays small:** the two-phase mechanism guarantees each packet sees
one version, so the transition checks reduce to the cross-version rows above rather than an exponential
number of mixed node states.

---

## 8. Lab environment

### 8.1 Host requirements (Linux)

| Item | Requirement |
|---|---|
| Kernel | 6.6 or later (Debian 13 or Ubuntu 24.04), with BTF available at `/sys/kernel/btf/vmlinux` |
| Machine | Target: 12 cores, 15 GB RAM, no swap (the project's verified target) |
| Toolchain | `clang`/`llvm` 16+, `libbpf-dev`, `bpftool`; Go (version per `go.mod`); Rust stable; `protoc`; `z3` 4.12+ |
| Lab | Docker, containerlab |
| Debugging | `tcpdump`/`tshark` (decodes Geneve), `xdp-tools`, `bpftrace`, `pwru`, `perf` |
| Traffic | `iperf3`, `scapy`, `trafgen` or `pktgen` |
| IPsec | strongSwan (in the tenant-site and node containers) |
| DPDK (later) | DPDK built from source or packaged; hugepages configured on the host |

Containers that load BPF need `CAP_BPF`, `CAP_NET_ADMIN` and `CAP_PERFMON`, or run privileged, and a bpffs
mount. All containers share the host's kernel.

### 8.2 Topology (`deploy/containerlab/tessellate.clab.yml`)

```mermaid
flowchart TB
    CL[client] --- R1
    AT[attacker] --- R1
    TA["tenant-a site<br/>10.0.0.0/24, GRE"] --- R1
    TB["tenant-b site<br/>10.0.0.0/24, IPsec"] --- R1
    R1["r1: FRR edge router<br/>ECMP to VIP and tunnel endpoints"]
    R1 --- N1[node1]
    R1 --- N2[node2]
    R1 --- N3[node3]
    R1 --- BE1[backend1]
    R1 --- BE2[backend2]
    subgraph MGMT["management network"]
        CP1[cp1]
        CP2[cp2]
        CP3[cp3]
        PR[proposer]
    end
```

- **Edge router:** `r1` runs FRR, reusing the existing `edge1` configuration. In the walking skeleton it
  uses static ECMP routes. Later each node announces its VIPs and tunnel endpoints over BGP and withdraws
  them when unhealthy.
- **Backends:** they decapsulate IP-in-IP with the kernel's `ipip` interface, hold the VIP on loopback, and
  reply directly to clients.
- **Tenant sites:** two tenants deliberately use the same `10.0.0.0/24`.

---

## 9. Security

| Threat | Mitigation |
|---|---|
| Proposer compromised or manipulated | It can only call `Propose`. Intent is schema-validated. Every change goes through the gate. Autonomous rules expire. Proposal rate and scope limits apply. |
| Telemetry poisoning (spoofed sources, crafted floods) | The LLM sees only structured fields. Protected prefixes and blast-radius budgets apply. Canary health gates watch the drop rate for legitimate traffic. The poisoning demo measures how often the attack succeeds. |
| Verifier bug | Runtime monitors don't depend on the verifier. Differential tests compare the verifier with the data plane. |
| Data-plane bug | Runtime monitors and local rollback. The previous version stays loaded until retired. |
| Control-plane split brain | Raft quorum. Nodes accept steps only from the current leader term. |
| Control plane unavailable | Nodes keep their active version. Autonomous rules expire in the data plane by themselves. |
| Privileged BPF loading | Only `tess-agent` loads programs, from objects built locally. |
| Audit | Every proposal, verdict, counterexample, activation and rollback is in the Raft log. |

---

## 10. Testing and measurement

### 10.1 Unit tests

- **Go:**
  - compiler determinism;
  - SMT encoding, against known satisfiable and unsatisfiable cases;
  - gate checks;
  - the rollout state machine, against fake nodes that fail on purpose.
- **Rust:**
  - packet parsers (property-based tests, and fuzzing until they never panic);
  - conntrack state machine;
  - table lookups;
  - the version swap.
- **BPF:** XDP and tc programs run on crafted packets with `BPF_PROG_TEST_RUN`, called from Go tests.
  No network is needed.

### 10.2 Differential tests

A packet corpus combines:
- random packets;
- boundary cases (prefix edges, port-range edges, IPv6 extension headers);
- every counterexample Z3 has produced.

The corpus runs through three paths: the XDP programs (`PROG_TEST_RUN`), the `tess-dp` lookup code, and
evaluation of the SMT model. **All three must give the same verdict for every packet.**

### 10.3 Scenario tests

Each claim has a scripted scenario (`make demo-<name>`) with pass/fail criteria, a fixed traffic mix and a
results file:

| Scenario | Claim it demonstrates | Pass criteria |
|---|---|---|
| `demo-unsafe-proposal` | Unsafe changes are rejected | The proposal is rejected. The counterexample packet, replayed, is mishandled under the proposed tables and not under the current ones. |
| `demo-leader-kill` | No packet sees mixed configurations | The leader is killed between activation batches. Zero version-mismatch counts. All nodes report one active version. |
| `demo-dataplane-bug` | Data-plane bugs are caught | A build flag injects a lookup bug (for example a wrong prefix mask). The monitors detect it and roll back within the target time. |
| `demo-poisoning` | Telemetry poisoning is contained | Spoofed floods impersonate a protected tenant. No change that violates the budget is activated. |
| `demo-loop-stability` | The loop stays stable | A sustained, shifting attack. The number of changes settles. No oscillation within the window. |
| `demo-lb-drain` | Backends drain without breaking connections | A backend is drained while 10,000 long-lived TCP connections run. Zero resets. |
| `demo-tenant-isolation` | Tenants stay isolated | Both tenants use the same prefixes. The isolation monitor reads zero. An IPsec rekey under load has zero loss. |
| `demo-hitless-upgrade` | Upgrades don't drop traffic | XDP and `tess-dp` are upgraded under load. Zero drops. Conntrack preserved. The handoff margin is reported. |
| `bench-io` | AF_XDP and DPDK are compared | AF_XDP and DPDK run the same tenant pipeline and traffic, and the report is written. |

### 10.4 Evaluating the proposer

The LLM proposer and the deterministic baseline run the same attack scenarios, including ones the baseline
was never designed for. Metrics:

- time to effective mitigation;
- legitimate traffic falsely blocked;
- proposals per accepted change;
- attack success rate under poisoning;
- number of changes (stability).

**This is the falsifiable core of the project:** does the LLM handle unfamiliar attacks better than the
baseline while the gate keeps every claim intact?

### 10.5 Measurement

- **Per-stage counters:** packets, drops by reason, and nanoseconds per stage, sampled.
- **Rates and latency:** packets per second per core, and latency percentiles from timestamped probe
  traffic.
- **Profiling:** flamegraphs with `perf`, and `bpftool prog profile`.
- **Caveat:** figures over veth are for comparison only (Section 3).

---

## 11. Milestones

The milestones are listed in build order. Each one ends in a working demo, and the project is presentable
once the LLM proposer milestone is complete.

| Order | Milestone | Exit criteria | Claims demonstrated |
|---|---|---|---|
| 1 | **Walking skeleton** | The lab comes up with `make up`. One XDP rule drops traffic. A rule IR and table set exist. The agent swaps versions atomically. A stub proposer and a trivial gate close the loop end to end. | None yet: it proves the loop works end to end |
| 2 | **XDP ingress** | Classification, Geneve stamping, mitigation rules with expiry, static fallback, drop reasons, telemetry. Covered by `PROG_TEST_RUN` tests. | None yet |
| 3 | **Rust pipeline** | AF_XDP workers, conntrack and firewall, two-version tables, owner-node forwarding with Maglev and second chance. Fail-closed behaviour verified. | None yet |
| 4 | **Z3 gate** | SMT encoding of table sets, the single-version invariants, counterexamples. The differential test suite passes. | Unsafe changes are rejected |
| 5 | **Raft rollouts** | Three-replica control plane, rollout plans, two-phase activation, cross-version checks. | No packet sees mixed configurations |
| 6 | **Runtime monitors** | tc egress monitors, health gates, canary comparison, local rollback. | Data-plane bugs are caught |
| 7 | **LLM proposer** | Situation builder, intent schema, LLM and baseline proposers, limits and damping, the evaluation harness. | Telemetry poisoning is contained; the loop stays stable |
| 8 | **Maglev layer 4 load balancer** | VIPs, the backend flow table, drain and reweight as actions the loop can take, load-balancer checks in the gate. | Backends drain without breaking connections |
| 9 | **GRE and per-tenant routing** | Per-tenant tables with overlapping prefixes, MSS clamping, ICMP "packet too big". | Tenants stay isolated (GRE) |
| 10 | **IPsec** | Stage 1 (kernel xfrm and strongSwan). Stage 2 (ESP in Rust, rekey as a version transition) as a stretch. | Tenants stay isolated (IPsec and rekeying) |
| 11 | **Hitless upgrades** | `bpf_link` replacement with versioned maps, and the `tess-dp` handoff. | Upgrades don't drop traffic |
| 12 | **DPDK backend** | A C shim behind `PacketIo`, and the comparison report. | AF_XDP and DPDK are compared |

The hitless-upgrades milestone can move earlier, for example right after the Rust pipeline, if upgrade
mechanics should be settled before the pipeline grows.

---

## 12. Repository layout

```
bpf/                         C eBPF programs: ingress.bpf.c, egress_monitor.bpf.c, shared headers
dataplane/                   Rust workspace
  tess-dp/                   pipeline daemon
  tess-tables/               table formats and lookups (shared by tests)
  tess-io/                   PacketIo interface, AF_XDP backend
  io-dpdk/                   C shim and FFI for the DPDK backend (DPDK milestone)
cmd/
  tess-cp/                   control plane
  tess-agent/                node agent
  tess-proposer/             situation builder and proposers
  tessctl/                   operator CLI
internal/                    shared Go packages: ir, compiler, verify (SMT), rollout, raftstore, telemetry
proto/                       protobuf: intent, rule IR, table set, gRPC APIs
deploy/containerlab/         tessellate.clab.yml and per-node configs
scenarios/                   demo scripts and pass/fail checks (make demo-*)
bench/                       traffic profiles and measurement scripts
docs/                        design.md (this file), per-milestone specs
```

The Go module stays at the repository root (one `go.mod`), and the Rust workspace is in `dataplane/`.

---

## 13. Changes from the 2026-08-09 design

| Area | Before | Now | Why |
|---|---|---|---|
| What the loop changes | SONiC CONFIG_DB/APPL_DB on SONiC-VS | Tessellate's own Linux data plane | Closing gaps 1 and 2 (Section 2.2) needs version-stamped packets and per-packet monitors, which a switch OS doesn't allow |
| eBPF | Telemetry probes only (kprobes, tracepoints) | The data plane itself (XDP, tc), plus telemetry and monitors | Makes "attest" possible, not just "observe" |
| Policy | BGP route-maps, prefix-lists, communities | Mitigation, firewall, load-balancer and tunnel rules in one intent language | A per-packet policy surface the data plane can check |
| Languages | C for eBPF, Go for all userspace | C for eBPF, Go for the control plane and agent, **Rust for the packet pipeline** | Rust's memory safety for a data path that parses untrusted packets |
| Verification | The final policy state | Executed tables, cross-version transitions, blast radius, plus runtime attestation | Gaps 1 and 2 |
| Consensus | Raft keeps policy identical | Raft commits rollout plans; data-plane versioning guarantees per-packet consistency | Agreement on a log isn't simultaneous application |
| Unchanged | | MIT licence, one root `go.mod`, `hashicorp/raft`, `cilium/ebpf`, Docker and containerlab, no Kubernetes, no CI, honest README claims | |

What happens to the existing work:
- `scripts/fetch-sonic-image.sh` is removed.
- PR #3's SONiC topology is superseded. Its FRR `edge1` configuration is reused for `r1`.
- The README is rewritten to describe only what exists.

---

## 14. Open questions

1. **LLM provider:** a local model for reproducibility or a hosted API for capability? Both behind the same
   interface, but which one is the default for the evaluation?
2. **Encapsulation:** Geneve, as chosen, against GUE (smaller, simpler to parse in XDP). Revisit after
   measuring the cost of parsing Geneve options during the XDP ingress milestone.
3. **`revoke` semantics:** should denying a destination revoke established connections by default, or only
   when the flag is set?
4. **Blast-radius budget:** the default value, and the length of the sampling window.
5. **BGP for VIPs:** announce VIPs from nodes over BGP from the Rust pipeline milestone onward (more
   realistic, adds health-based withdrawal), or keep static ECMP until the load-balancer milestone?
6. **IPsec stage 2 keying:** static SAs, or consume SAs negotiated by strongSwan?

---

## 15. Glossary

| Term | Meaning |
|---|---|
| AF_XDP | A Linux socket type that delivers packets from an XDP program straight to userspace through a shared memory region (UMEM). |
| Blast radius | The share of recent legitimate traffic a change would affect. |
| Canary | The first nodes to activate a new version, compared against the rest. |
| Conntrack | Connection tracking: per-flow state such as the TCP state and the version that admitted the flow. |
| Geneve | A UDP encapsulation with a 24-bit network identifier (VNI) and extensible options (RFC 8926). |
| Maglev | Google's consistent-hashing scheme for L4 load balancers. Small backend changes remap few flows. |
| Owner node | The node holding a flow's state, chosen by consistent hashing over the node set. |
| Table set | The compiled, versioned, content-addressed tables the data plane executes and Z3 verifies. |
| Two-phase update | Install the new version alongside the old one, switch which version ingress stamps, then retire the old one. |
| XDP | eXpress Data Path: eBPF programs that run in the network driver before the kernel allocates socket buffers. |

---

## 16. References

- Reitblatt, Foster, Rexford, Schlesinger, Walker. "Abstractions for Network Update." SIGCOMM 2012.
- Eisenbud et al. "Maglev: A Fast and Reliable Software Network Load Balancer." NSDI 2016.
- Olteanu et al. "Stateless Datacenter Load-balancing with Beamer." NSDI 2018.
- Høiland-Jørgensen et al. "The eXpress Data Path: Fast Programmable Packet Processing in the Operating
  System Kernel." CoNEXT 2018.
- Fogel et al. "A General Approach to Network Configuration Analysis" (Batfish). NSDI 2015.
- RFC 8926 (Geneve), RFC 2784 (GRE), RFC 4303 (ESP), RFC 7296 (IKEv2), RFC 4786 (operating anycast).
- Cloudflare blog: "Unimog - Cloudflare's edge load balancer"; "L4Drop: XDP DDoS Mitigations";
  "A deep-dive into Cloudflare's autonomous edge DDoS protection"; "Details of the Cloudflare outage on
  July 2, 2019".
- Meta engineering blog: "More details about the October 4 outage" (2021).
