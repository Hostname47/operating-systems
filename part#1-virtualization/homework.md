# process-run.py — Summary

A simulator that shows how a process moves between **RUNNING**, **READY**, **BLOCKED**, and **DONE** as it executes CPU and I/O instructions, depending on scheduling policy.

## Process States

| State   | Meaning                                            |
| ------- | -------------------------------------------------- |
| RUNNING | Process is on the CPU right now                    |
| READY   | Process could run, but another process has the CPU |
| BLOCKED | Process is waiting on I/O                          |
| DONE    | Process has finished                               |

## Key Concepts

- **Process** = sequence of instructions, each either `cpu` (compute) or `io` (issue I/O and wait).
- **`-l X:Y`** — X instructions, Y% chance each is a CPU instruction (so `0` = pure I/O, `100` = pure CPU).
- **I/O cost**: an I/O instruction = 1 tick to issue, `IO_LENGTH` ticks BLOCKED (default 5), then 1 tick `io_done`.
- **`-S` (switch policy)** — decides _when_ the OS switches to another process:
  - `SWITCH_ON_IO` (default): switch the instant a process issues I/O → lets another process use the CPU while the first is blocked.
  - `SWITCH_ON_END`: never switch until the current process is fully done, even while it's blocked → CPU sits idle during I/O.
- **`-I` (I/O-done policy)** — decides what happens when blocked I/O finishes:
  - `IO_RUN_LATER`: the process goes back into the ready queue, runs whenever its turn comes.
  - `IO_RUN_IMMEDIATE`: the process is run right away (preempting whatever was running).
- **`-c`** computes the trace, **`-p`** prints CPU/IO utilization stats.
- **Core lesson**: utilization depends on _scheduling policy_, not just the workload. Overlapping one process's I/O wait with another process's CPU work is the key to keeping the CPU busy.

---

## Homework Answers

**1. `-l 5:100,5:100`**
Both processes are 100% CPU, no I/O at all → CPU is busy every single tick.
**Answer: CPU utilization = 100%** (10 ticks total, all CPU).

**2. `-l 4:100,1:0`** (CPU process first, I/O process second)
Process 0 (4 CPU instrs) runs ticks 1–4. Process 1 (1 I/O instr) then issues I/O at tick 5, is BLOCKED for 5 ticks, completes I/O at tick 11.
**Answer: Total time = 11 ticks**, CPU idle while process 1 is blocked (no overlap, since process 0 already finished).

**3. `-l 1:0,4:100`** (order switched: I/O process first)
Process 0 issues I/O at tick 1 and immediately blocks; the scheduler switches to process 1, which runs its 4 CPU instructions _while_ process 0 is blocked. Process 0's I/O finishes around tick 7.
**Answer: Total time = 7 ticks.** Order matters a lot — running the I/O-bound process first lets its wait overlap with the other process's CPU work, finishing faster than question 2.

**4. `-l 1:0,4:100 -S SWITCH_ON_END`**
The OS won't switch processes until the current one is _completely_ finished — even though process 0 is just sitting BLOCKED on I/O, the CPU stays idle instead of running process 1.
**Answer: Total time = 11 ticks**, same inefficiency as Q2 — the CPU is wasted during the I/O wait because the policy forbids switching early.

**5. `-l 1:0,4:100 -S SWITCH_ON_IO`**
This is the default/efficient policy — same as Q3: the OS switches to process 1 the moment process 0 blocks on I/O.
**Answer: Total time = 7 ticks**, confirming that switching on I/O (instead of waiting till end) is strictly better.

**6. `-l 3:0,5:100,5:100,5:100 -S SWITCH_ON_IO -I IO_RUN_LATER`**
Process 0 (all I/O) blocks immediately and repeatedly; the three CPU-bound processes fill in the gaps. But because `IO_RUN_LATER` doesn't rush process 0 back onto the CPU when its I/O completes, it sits READY until its turn comes round, repeatedly re-issuing I/O late.
**Answer:** the CPU stays fairly busy (CPU-bound processes fill the gaps), but **I/O is not overlapped well** — process 0 ends up running its I/O instructions slowly, spaced out, so the I/O device is underused for parts of the run. Resources aren't fully optimized.

**7. Same processes with `-I IO_RUN_IMMEDIATE`**
As soon as process 0's I/O completes, it's run right away (preempting the current process) so it can immediately issue its _next_ I/O instruction.
**Answer:** This keeps the I/O device busy far more continuously, since process 0 doesn't wait its turn to re-issue I/O. **Better overall resource utilization** — both CPU and I/O device stay busier, because a process that just finished I/O is likely to want the CPU only briefly before issuing I/O again, so running it immediately keeps the I/O pipeline full.

**8. `-s 1/2/3 -l 3:50,3:50` with various `-S`/`-I` combos**
These use random seeds, so exact traces vary — the point is conceptual:

- `IO_RUN_IMMEDIATE` vs `IO_RUN_LATER`: immediate tends to **keep I/O devices busier** (re-issues I/O sooner); later can leave I/O idle while waiting for a turn.
- `SWITCH_ON_IO` vs `SWITCH_ON_END`: switching on I/O **keeps the CPU busier** by overlapping with blocked processes; switching only on end **wastes CPU time** during I/O waits.
  **Answer:** No single fixed number — use `-c`/`-p` to check predictions, but the general rule holds: switching early (on I/O) and resuming I/O-finishers immediately both improve utilization.
