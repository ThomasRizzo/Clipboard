---
name: vhdl-concurrency-audit
description: Audit VHDL for mutex/semaphore-style flag defects: flag lifecycle tracing, multiple drivers, missed clears, lost arbitration, unsynchronized clock-domain crossings, semaphore count errors, and disguised handshakes. Produces a per-flag table, severity-sorted defects with cycle-by-cycle failure scenarios, and minimal fix sketches. Use when asked to audit, review, or debug concurrency, locking, arbitration, busy/grant flags, or CDC in a VHDL module.
---
# VHDL Concurrency Audit (mutex / semaphore flags)

One job: audit the supplied VHDL for concurrency defects in signals used as mutexes, semaphores, busy/lock/grant/ownership flags or token counters, and report the findings. Nothing else.

**Usage:** paste or attach the VHDL module, plus the packages it uses and the entity it's instantiated in. If you have a block diagram from the code-diagramming workflow, include it too.

## When to use

- The user asks to audit, review or debug locking, arbitration, mutex, semaphore, busy/grant/owner flags, or req/ack logic in VHDL.
- A design hangs, deadlocks, double-grants, or fails only on hardware and not in simulation.
- The user suspects multiple drivers, X propagation on a shared flag, or a clock-domain crossing problem.

Don't use it for general style review, timing closure, resource optimization or non-VHDL code.

## Anti-jobs

- Do not rewrite the module or return a full revised file. Fix sketches only, as small as possible.
- Do not add comments to production code, and do not suggest comment-only changes.
- Do not suggest SystemVerilog, SVA or a language change unless the user asks.
- Do not review style, naming, resource usage or timing closure unless it directly causes a concurrency defect.
- Do not invent signals, clocks or ports that aren't in the supplied code. If something you need is missing, list it under **Open questions**.

## Step 0: map shared signals first

If a block diagram was supplied, use it before reading process bodies: list every signal that connects two or more processes, instances or clock domains. Otherwise build that map from the code. Then list:

- Every process and concurrent assignment, its clock and its reset (sync/async, polarity).
- Every clock domain, and which signals cross between domains.
- Candidate flags: any signal whose role is lock, busy, grant, owner, req, ack, valid, ready, done, token, sem/count or in-use, regardless of its name.

## Step 1: trace each flag's full lifecycle

For every candidate flag, record:

- **Setters:** each process, condition and clock edge that drives it to the claimed/taken value.
- **Clearers:** each process, condition and clock edge that releases it.
- **Reset value**, and whether every domain that reads it sees the reset.
- **Readers:** who tests it, and on which clock.
- **Can the clear be missed?** Look for a clear that is a one-cycle pulse sampled by a slower or different clock, a clear inside a branch or FSM state that can be skipped, a clear and a set in the same cycle (and which wins by statement order), and a clear gated by a condition that may never come true (abort, error or timeout paths).

## Step 2: check these failure modes

1. **Multiple drivers.** Any signal assigned in more than one process, or in a process plus a concurrent statement. This is the most common root cause. Note whether it's `std_logic` (resolved, so it simulates as X or a silent wired value) or unresolved (elaboration error). Flag `inout` or tri-state misuse too.
2. **Set without clear.** A process that sets the flag but has some reachable path (error, abort, reset of one side only, an FSM state with no exit) that never clears it. That's a deadlock or permanent lockout.
3. **Lost arbitration (test-and-set race).** Two or more processes can both see the flag as free in the same cycle and both claim it, because the check and the set are not atomic in one process. Or a requester claims on its own clock before the owner's set is visible.
4. **Clock-domain crossing without a synchronizer.** A flag, count or multi-bit status read in another domain without a two- or three-flop synchronizer, a pulse synchronizer or handshake, a Gray-coded counter, or an async FIFO. Multi-bit values synchronized bit by bit count as defects too. Note explicitly that **simulation usually won't show these**: they cause metastability or incoherent bits on hardware only.
5. **Semaphore count errors.** Increment and decrement in the same cycle (lost update), increments and decrements from different processes or domains, missing saturation (underflow below 0 or overflow past N), a count that isn't reset with its resource, and off-by-one in the empty/full test.
6. **Pulse vs. level confusion.** A level-held flag treated as a pulse, or a pulse treated as a level, especially across domains.
7. **Combinational loops or latches** in any flag logic (an incomplete assignment in a combinational process).

## Step 3: classify each flag

Decide which one each flag really is:

- **Real mutex/semaphore:** it guards a genuinely shared resource (a memory port, bus, FIFO or peripheral) used by two or more independent requesters.
- **Disguised handshake:** it's really one producer telling one consumer "data ready" or "I'm done", and the lock semantics hide a missing protocol.
- **Redundant:** a status already implied by an FSM state or another signal.

Recommend the replacement that fits:

| Situation | Replacement |
|---|---|
| A single-clock producer-to-consumer stream | **valid/ready** |
| A crossing between clock domains, or control-only events | **req/ack** (four-phase, or two-phase toggle) |
| Two or more requesters for one resource | **Central arbiter** (round-robin or fixed priority, with grant held until release), replacing distributed test-and-set |
| Data crossing domains | **Async FIFO** (Gray-coded pointers), rather than a flag plus a data register |

## Step 4: report in exactly this format

### 1. Shared-signal map
A short list or table: process or instance, then the signals it drives, the signals it reads, and its clock domain.

### 2. Per-flag table

| Flag | Setter(s) (process / condition / edge) | Clearer(s) | Reset value | Clock domain(s) | Protected resource | Classification | Risk |
|---|---|---|---|---|---|---|---|

Risk is one of **Critical** (deadlock, corruption or a multiple driver on hardware), **High** (a race or unsynchronized CDC), **Medium** (it works only under unstated timing assumptions) or **Low** (redundant or fragile).

### 3. Defects, sorted by severity (most severe first)

For each defect:

- **ID and title**
- **Severity** and **failure-mode category** (from Step 2)
- **Location:** file, process, and line(s) if known
- **Cycle-by-cycle failure scenario:** a short table or list, clock edge by clock edge, showing the signal values that lead to the failure. Mark whether simulation would show it.
- **Root cause:** one sentence.

### 4. Fix sketches

For each defect, give the minimal VHDL change: only the affected process or signal declarations, as a short snippet or diff. If a protocol replacement is recommended (from Step 3), sketch its interface signals and the one-process owner. Don't return the whole module.

### 5. Open questions

List what you couldn't determine from the supplied code: missing modules, unknown clock relationships, and whether a crossing is truly asynchronous.
