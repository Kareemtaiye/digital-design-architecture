# 28: Deeper Pipelines

## Why make a pipeline longer

Apart from better manufacturing, the easiest way to speed up the clock is to chop the pipeline into more stages. Each stage then holds less logic, so it can finish sooner and the clock can run faster. The classic pipeline in the book has five stages. Real processors commonly use 8 to 20. The SweRV EH1, an open-source RISC-V core from Western Digital, has nine.

## What stops it from going on forever

Three things limit the number of stages.

1. **Hazards.** A longer pipeline has more dependencies between instructions in flight. Forwarding fixes some of them, but others need stalls, and every stall raises CPI.
2. **Sequencing overhead.** Each pipeline register costs setup time and clock-to-Q delay, plus some clock skew. That overhead is paid in every stage, so splitting the logic into more pieces gives smaller and smaller gains.
3. **Cost.** More stages means more pipeline registers and more hardware to handle hazards.

## Connection to the performance equation

Execution time = instructions x CPI x clock period.

A deeper pipeline lowers the clock period but tends to raise CPI, because of more stalls and bigger branch penalties. Whether it wins depends on which effect is larger. This is the same lesson as the multicycle: paying register overhead at every step eats into the gain from making the steps shorter. The difference is that a pipeline starts a new instruction every cycle, so it still comes out ahead.

## Why this leads to branch prediction

The deeper the pipeline, the later a branch gets resolved, and the more instructions have to be flushed after a wrong guess. That is why deeper pipelines depend heavily on good branch prediction.
