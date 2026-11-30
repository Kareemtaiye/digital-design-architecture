# 29: Branch Prediction

## The problem

An ideal pipeline has a CPI of 1. A wrongly guessed branch is a big reason it doesn't. When a branch turns out to be mispredicted, every instruction fetched after it has to be flushed. The deeper the pipeline, the later the branch is resolved, so the more instructions are thrown away. To avoid this, most pipelined processors use a branch predictor to guess whether each branch will be taken.

The pipeline in doc 24 used the simplest guess: branches are never taken.

## Static prediction

Static prediction uses a fixed rule that doesn't depend on the program's history. The common rule looks at the direction of the branch:

- **Backward branches are predicted taken.** These close a loop and jump back to repeat it. Loops run many times, so they're usually taken.
- **Forward branches are predicted not taken.** These sit at the top of a loop and jump past it when the condition fails. Loops run many times, so they're usually not taken.

It works well on loops but poorly on other forward branches, because without knowing the program they are hard to predict.

## Dynamic prediction

Dynamic predictors use the history of the program. They keep a table of the last few hundred or thousand branches that ran. This table is called a branch target buffer. For each branch it stores the destination of the branch and a history of whether it was taken.

The predictor works in the Fetch stage, so it can decide what to fetch on the next cycle. If it predicts taken, the processor fetches from the destination stored in the buffer.

## A worked example: the loop from the book

```
        addi s1, zero, 0     # sum = 0
        addi s0, zero, 0     # i = 0
        addi t0, zero, 10    # t0 = 10
for:    bge  s0, t0, done    # i >= 10 ?
        add  s1, s1, s0      # sum = sum + i
        addi s0, s0, 1       # i = i + 1
        j    for
done:
```

The loop runs 10 times. The `bge` executes 11 times per run: not taken 10 times, then taken once on the last check.

**1-bit predictor.** It remembers whether the branch was taken last time and predicts the same thing again.

- During the loop it predicts not taken and is right.
- On the last check the branch is taken, so it's wrong, and it now remembers "taken".
- When the loop runs again, the first check predicts taken, which is wrong again.
- So it mispredicts twice per run, on the first and last checks. That's 2 of 11.

**2-bit predictor.** It has four states: Strongly Not Taken, Weakly Not Taken, Weakly Taken and Strongly Taken. A taken branch moves one step toward Strongly Taken. A not-taken branch moves one step toward Strongly Not Taken. It predicts taken when it is in either "taken" state.

- During the loop it sits in Strongly Not Taken and predicts correctly.
- The last check is taken, so it's wrong, but the predictor only moves to Weakly Not Taken.
- When the loop runs again, it still predicts not taken for the first check, and is right.
- So it mispredicts once per run, on the last check only. That's 1 of 11. It's called 2-bit because four states need two bits.

**A side observation.** For this particular branch, the static rule (forward, so not taken) also mispredicts only once per run. It ties with the 2-bit predictor here. Dynamic predictors pull ahead on branches where the static rule is wrong, such as branches that depend on data.

The book says `beq` in one place in this example, but the code uses `bge`. That looks like a small typo.

## How much it costs in CPI

Added CPI = branch frequency x misprediction rate x misprediction penalty.

Suppose 20% of instructions are branches and 10% of those are mispredicted.

- In the five-stage pipeline, the penalty is 2 cycles: 0.2 x 0.1 x 2 = 0.04 added to CPI.
- If the pipeline were deep enough for a 10-cycle penalty: 0.2 x 0.1 x 10 = 0.20 added to CPI.

The same predictor costs five times as much on the deeper pipeline. That's why deep pipelines need accurate predictors. Good predictors reach better than 90% accuracy on typical programs, and the book notes that predictors can track even more history to improve further.
