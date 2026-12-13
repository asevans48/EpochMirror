# Training performance: the profiler, mixed precision and batch size

Status: Draft for review
Last updated: 2026-12-12

A run that is slower than it should be costs money on paid compute and patience everywhere. The usual cause is not the model. It is the data loader, a batch size chosen by habit, or full-precision arithmetic where half would do. This note plans the tools that find and fix those. It describes behaviour, not implementation.

## Short answer

- **A profiler** shows where the time of an iteration goes, in the same phases the product already steps through, and where memory goes by layer.
- **It gives a reading**: what the bottleneck is, in a sentence, with the figures behind it.
- **Mixed precision** is one switch, tried first on a short branch: the speed and memory it gains, and a check that the loss still behaves.
- **A batch-size finder** finds the largest batch that fits and the batch size that gives the best throughput.
- **Gradient accumulation** gives a large effective batch on a small memory, and the product is clear about what an iteration then means.
- **Every suggestion is measured by a short trial on a branch**, not estimated. The run itself is not changed until the user accepts.

## The profiler

### Where the time goes

A training iteration already has phases the kernel can pause between: forward, loss, backward, optimiser update. The profiler times those, and what happens around them.

| Part of an iteration | What it covers |
|---|---|
| Waiting for data | Reading, decoding, augmenting and batching, when the model is ready and the batch is not |
| Moving to the device | Copying the batch to the GPU |
| Forward | By layer, on request |
| Loss | |
| Backward | By layer, on request |
| Optimiser update | |
| The product's own recording | Watches, summaries, health signals. Shown because it should be small, and so that nobody has to wonder. |

Worked example, one iteration of 212 ms:

| Part | Time | Share |
|---|---|---|
| Waiting for data | 96 ms | 45.3% |
| Moving to the device | 9 ms | 4.2% |
| Forward | 38 ms | 17.9% |
| Loss | 2 ms | 0.9% |
| Backward | 51 ms | 24.1% |
| Optimiser update | 11 ms | 5.2% |
| The product's own recording | 5 ms | 2.4% |

The reading: "Waiting for data is the bottleneck. The GPU is idle for nearly half of each iteration." No amount of work on the model will speed this run up. More loader workers will.

### Memory

Memory in use on the device, over an iteration, with the peak marked; and by layer, the memory held by its weights, its activations and its gradients. This shows which layer sets the limit on batch size.

### How it behaves

- **Off by default, and free when off.** Timing every layer has a cost, so the detailed profile runs for a set number of iterations and stops. The phase totals are cheap and always on.
- **It says what it cost.** A profile reports its own overhead.
- **It works on every compute target.** The figures name the target, since they mean nothing without it.
- **It is recorded.** A profile is kept with the run, so two can be compared before and after a change.
- **A health rule watches the commonest problem.** Rule R-13 warns when a run spends much of its time waiting for data.

## Mixed precision

Most of a network's arithmetic can be done in 16 bits without harm, which roughly halves memory and is much faster on hardware built for it. A few operations cannot, and those stay at 32 bits. The framework handles this; the product's job is to show whether it worked.

Turning it on runs a short trial on a branch first:

| Shown | Example |
|---|---|
| Time per iteration, before and after | Forward and backward 89 ms → 54 ms |
| Peak memory, before and after | 9.8 GB → 6.1 GB |
| The loss over the trial, both ways, on one chart | Within tolerance over 200 iterations |
| Any values that were not finite | None |

If the loss parts company with the full-precision run, or values stop being finite, the product says so and does not switch. Once on, the existing rule for values that are not finite (R-1) says when mixed precision was in use, since it is then the first suspect.

Mixed precision is about training speed. Storing a finished model in fewer bits is [compression](compression.md).

## Batch size

### The finder

Batch size is usually set by trying sizes until one crashes. The finder does that on a branch: it doubles the batch until memory runs out, then reports:

- the largest batch that fits, with some headroom;
- examples per second at each size tried, since the largest is not always the fastest;
- a suggestion.

It also says what else must change. A different batch size shifts the useful learning rate, so the product offers to run the [learning-rate finder](search-and-training-setup.md) again.

### Gradient accumulation

When the batch that training needs does not fit in memory, gradients from several small batches can be added up before one update. Eight batches of 32 behave, nearly, as one batch of 256.

The product keeps the units straight, because they are easy to confuse:

- An **iteration** remains one optimiser update. It now covers several forward and backward passes.
- The cursor shows both: "iteration 412, pass 3 of 8".
- Stepping by phase goes through each pass.
- Charts are per iteration, as before.

It also says where accumulation differs from a true large batch: layers that normalise over the batch still see the small one.

## Later

- An average of recent weights kept beside the live ones and evaluated in their place (TRN-17). Often a steadier model for no extra training.

## Where this is computed

In the runner's `training` component, with the kernel's phase boundaries supplying the timing points. The finder and the mixed-precision trial are branches on the timeline like any other.

## Limits to be honest about in the product

- **A profile describes one machine and one moment.** A loader that is the bottleneck on a laptop may not be on a server with fast disks.
- **Timing GPU work is subtle.** Work is queued and finishes later; the profiler waits for it to finish when timing a phase, which is itself a small cost, and it says so.
- **Mixed precision gains little on hardware without support for it.** The trial shows that, too.
- **The largest batch is not the best batch.** Very large batches can generalise worse. The finder reports speed, not quality.

## Requirements added by this note

| Id | Requirement | Priority |
|---|---|---|
| TRN-13 | Mixed precision as one switch, tried on a branch first, with speed, memory and the loss compared | P1 |
| TRN-14 | A profiler: time by part of an iteration and by layer, memory by layer, a reading of the bottleneck | P1 |
| TRN-15 | A batch-size finder: the largest that fits, and throughput at each size | P1 |
| TRN-16 | Gradient accumulation, with the cursor and step units kept clear | P1 |
| TRN-17 | An average of recent weights kept and evaluated | P2 |

The full statements are in [02 — Requirements](../scope/02-requirements.md).

## Open design points

- How the detailed profile is taken, and what overhead is acceptable. Design question D62.
- Whether the loader's settings can be tuned by a short trial, as batch size is.
- How a profile is shown for a classic model, where the phases are the algorithm's own.
- How the finder leaves the device clean after deliberately running out of memory.

## Related

- [Search and training set-up](search-and-training-setup.md): the learning-rate finder, which a change of batch size calls for
- [Compression](compression.md): fewer bits for a finished model, as opposed to faster training
- [Cost and billing](cost-and-billing.md): what a slow run costs on paid compute
- [Health rules and limits](health-rules.md): waiting for data (R-13), slow (R-10), values not finite (R-1)
- [Stitch prompts](stitch-prompts.md), prompt 102; on its own in [Stitch prompts to add: insight and performance](../stitch/insight-and-performance.md)
- Runner component: [training](../../backend/src/epochmirror/runner/training/README.md). Frontend feature: [tuning](../../frontend/src/features/tuning/README.md)
