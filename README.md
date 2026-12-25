# blood-crdt

Pure-Blood state-based and delta-state Conflict-free Replicated Data Types (CRDTs) with [`pkg/verify`](https://github.com/anomalyco/blood/tree/main/pkg/verify) algebraic semilattice and convergence proofs.

- **Zero `unsafe`**, **zero FFI**, and **minimal capabilities** (`caps: []` for the entire library).
- **6 CRDTs with full-state and delta-state replication:** `GCounter`, `PNCounter`, `LwwRegister<T>`, `OrSet<T>`, `Rga<T>`, and `MvRegister<T>`.
- **Serialization-friendly plain data:** every CRDT and delta exposes deterministic sorted snapshot constructors and accessors (`from_entries`/`to_entries`, `from_snapshot`/`to_nodes`/`to_tombstones`, etc.).
- **Algebraically verified with `pkg/verify`:** randomized property proofs of all join-semilattice axioms, arbitrary-order (including non-causal) delta convergence tests, differential delta-vs-full equivalence tests, exhaustive BFS model checks (`Proof.Proved`) over bounded replica networks, and fail-first mutation gates.

## Install

Requires **Blood `0.0.22`**:

```sh
blood pkg add github:travisjeffery/blood-crdt@v0.1.0 --name crdt
blood pkg lock
```

All library types live under `namespace crdt` (the package name is `crdt` because Blood fetched package names use lowercase words without hyphens). Because `crdt` declares `caps: []`, no capability grants are required in your `package.blood`.

## Usage

The snippet below is compiled and executed by [`examples/src/main.blood`](examples/src/main.blood):

```blood
namespace crdt_examples

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError, crdt.Error } {
    // 1. GCounter with delta replication
    let a = crdt.GCounter.new()
    let b = crdt.GCounter.new()
    let d1 = a.increment("node-a", 3)?
    let d2 = b.increment("node-b", 5)?
    a.merge_delta(d2)
    b.merge_delta(d1)
    assert a.value()? == 8 && a == b

    // 2. PNCounter with concurrent increments and decrements
    let pn_a = crdt.PNCounter.new()
    let pn_b = crdt.PNCounter.new()
    let pn_d1 = pn_a.increment("node-a", 10)?
    let pn_d2 = pn_b.decrement("node-b", 4)?
    pn_a.merge_delta(pn_d2)
    pn_b.merge_delta(pn_d1)
    assert pn_a.value()? == 6 && pn_a == pn_b

    // 3. LWW-Register with timestamp and replica ID tie-break
    let reg_a = crdt.LwwRegister.new<str>()
    let reg_b = crdt.LwwRegister.new<str>()
    let rd1 = reg_a.set("alpha", 100, "node-a")?
    let rd2 = reg_b.set("beta", 100, "node-b")?
    reg_a.merge_delta(rd2)
    reg_b.merge_delta(rd1)
    assert reg_a == reg_b && reg_a.value_cloned() == .Some("beta")

    // 4. OR-Set with concurrent remove and re-add (add-wins)
    let set_a = crdt.OrSet.new<str>()
    let set_b = crdt.OrSet.new<str>()
    let add_milk = set_a.add("milk", crdt.Dot.new("node-a", 1)?)?
    set_b.merge_delta(add_milk)
    let rm_milk = set_a.remove("milk")
    let readd_milk = set_b.add("milk", crdt.Dot.new("node-b", 1)?)?
    set_a.merge_delta(readd_milk)
    set_b.merge_delta(rm_milk)
    assert set_a == set_b && set_a.contains("milk")

    // 5. RGA collaborative text with concurrent inserts at the same position
    let doc_a = crdt.Rga.new<str>()
    let doc_b = crdt.Rga.new<str>()
    let ins_h = doc_a.insert_at(0, "H", crdt.LamportId.new(1, "a")?)?
    let ins_i = doc_a.insert_at(1, "i", crdt.LamportId.new(2, "a")?)?
    doc_b.merge_delta(ins_h)
    doc_b.merge_delta(ins_i)
    let bang_a = doc_a.insert_at(2, "!", crdt.LamportId.new(3, "a")?)?
    let q_b = doc_b.insert_at(2, "?", crdt.LamportId.new(3, "b")?)?
    doc_a.merge_delta(q_b)
    doc_b.merge_delta(bang_a)
    assert doc_a == doc_b && crdt.rga_join_str(doc_a) == "Hi?!"

    // 6. MV-Register preserving concurrent sibling writes
    let mv_a = crdt.MvRegister.new<str>()
    let mv_b = crdt.MvRegister.new<str>()
    let mvd1 = mv_a.set("node-a", "red")?
    let mvd2 = mv_b.set("node-b", "blue")?
    mv_a.merge_delta(mvd2)
    mv_b.merge_delta(mvd1)
    assert mv_a == mv_b && mv_a.len() == 2

    std.sys.Stdio.write_out("converged\n")?
}
```

## API Overview

### Core Types & Trait (`src/types.blood`)

| Item | Description |
|---|---|
| `crdt.JoinSemilattice` | Trait (`join`, `leq`) implemented by all 6 CRDTs and all 6 `*Delta` types |
| `crdt.Dot` | Validated causal event tag `{ replica: str, seq: u64 }` (`seq >= 1`, non-empty `replica`) |
| `crdt.LamportId` | Validated Lamport timestamp `{ clock: u64, replica: str }` (`clock >= 1`) |
| `crdt.LwwStamp` | Validated LWW timestamp `{ timestamp: u64, replica: str }` |
| `crdt.Error` | Typed failure enum: `EmptyReplica`, `ZeroClock`, `Overflow`, `DuplicateDot`, `IndexOutOfRange`, `UnknownId`, `DuplicateId` |

### CRDTs & Deltas

Every CRDT exposes:
- In-place `merge(mut self, other)` and `merge_delta(mut self, delta)`
- Pure functional `joined(a, b)` and semilattice partial order `leq(a, b)`
- Delta mutators returning a minimal `<Type>Delta` that itself supports `merge`, `joined`, `leq`, and `is_empty`
- `to_delta()` for full-state catch-up and plain-data snapshot helpers for serialization

| Type | Delta Type | Local Mutators | Queries |
|---|---|---|---|
| `crdt.GCounter` | `GCounterDelta` | `inc`, `increment` | `value`, `value_saturating`, `replica_value`, `replica_count`, `is_empty`, `to_entries` |
| `crdt.PNCounter` | `PNCounterDelta` | `inc`, `dec`, `increment`, `decrement` | `value` (`i64`, exact full-range), `pos`, `neg`, `is_empty` |
| `crdt.LwwRegister<T>` | `LwwRegisterDelta<T>` | `set` | `value` (view), `value_cloned`, `stamp`, `entry`, `is_empty` |
| `crdt.OrSet<T>` | `OrSetDelta<T>` | `add`, `remove` | `contains`, `len`, `is_empty`, `values`, `tombstone_count`, `to_entries`, `to_tombstones` |
| `crdt.Rga<T>` | `RgaDelta<T>` | `insert_at`, `insert_after`, `delete_at`, `delete_id` | `to_vec`, `get_cloned`, `id_at`, `visible_ids`, `len`, `is_empty`, `max_clock`, `total_nodes`, `tombstone_count`, `to_nodes`, `to_tombstones`, `rga_join_str` |
| `crdt.MvRegister<T>` | `MvRegisterDelta<T>` | `set`, `clear` | `values`, `len`, `is_empty`, `to_entries`, `to_clock` |

## Architecture Notes

- **Canonical state normalization:** Semilattice equality (`==`) relies on canonical representations: `GCounter` omits zero-valued slots, `OrSet` keeps live `entries` strictly disjoint from `tombstones` and prunes empty dot sets, and `MvRegister` maintains `1 <= dot.seq <= clock[dot.replica]`.
- **Unconditional LWW semilattice laws:** `LwwRegister<T>` resolves writes by `(timestamp, replica)` and breaks ties on `value` (`T: std.Ord`) if two distinct values ever share an identical `(timestamp, replica)`, so commutativity, associativity, and idempotence hold unconditionally over the entire domain.
- **Non-causal, cycle-safe RGA:** `Rga<T>` stores a monotonic `nodes` map and `tombstones` set and linearizes via an iterative (stack-overflow-safe) pre-order DFS of the parent tree rooted at `HEAD`, sorting sibling children in descending `LamportId` order. Concurrent runs typed at the same position do not interleave, and deltas delivered completely out of causal order (child before parent, or delete before insert) still converge to the exact same state and sequence.
- **Exact signed `PNCounter.value()`:** Computes `pos - neg` using unsigned difference checks so exact cancellations (e.g. `u64.MAX - u64.MAX == 0`) and `i64.MIN` succeed without trapping, while true overflows fail with `Error.Overflow`.
- **Workspace separation:** The root `package.blood` publishes only the capability-free `blood-crdt` library. Runnable examples live in the `examples/` workspace member so downstream consumers fetching `blood-crdt` never inherit `main` or `.Stdio` capability requirements.

## Capabilities

- **`crdt` (`package.blood`):** `caps: []`, `test_caps: []`, zero `unsafe`, zero FFI. Callers supply replica IDs, timestamps, and unique dots explicitly.
- **`crdt.examples` (`examples/package.blood`):** `caps: [.Stdio]` solely to print the example summary.

## Verification & Testing

Run the full check, lint, test, and build suite:

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build crdt_examples.main
blood run crdt_examples.main
```

### What `pkg/verify` Checks (`src/verify_proofs_tests.blood`)

- **Semilattice axiom properties (`verify.property`, 200 trials each):** Commutativity, associativity, idempotence, inflation (`a <= join(a, b)`), reflexivity, transitivity, antisymmetry, and order equivalence (`leq(x, y) <=> join(x, y) == y`) for all 6 CRDTs and all 6 `*Delta` types.
- **Arbitrary-order delta convergence (`verify.property`, 200 trials each):** Random multi-replica operation histories where peers apply deltas in independent random permutations (including non-causal orderings) and composed delta batches, proving exact convergence to full-state merges.
- **Differential equivalence (`verify.compare`, 120 trials):** Compares delta-batched RGA replication against a full-state all-pairs merge oracle with ShortLex shrinking.
- **Exhaustive BFS model checks (`verify.spec` + `Spec.explore` -> `Proof.Proved`):**
  - 3-replica `GCounter` network (monotonicity, semilattice laws, exact global sum convergence).
  - 2-replica `OrSet` network (semilattice laws, live/tombstone disjointness, exact add-wins mathematical oracle).
  - 2-replica `Rga` collaborative editing network (semilattice laws, sequence convergence, non-interleaving of concurrent runs).
- **Fail-first mutation gate (`verify.breaks`):** Confirms the property harness catches a deliberately broken non-commutative LWW merge.

## Status

`blood-crdt` v0.1.0 targets **Blood `0.0.22`** (pre-alpha; Blood makes no backwards-compatibility guarantees before 1.0). `blood-crdt` itself performs no cryptography or network/TLS I/O (note that Blood's own crypto and TLS packages are unaudited and not for production use).

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Travis Jeffery.
