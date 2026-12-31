# j360 on a laptop

The original weight file occupied **13.58 GB**. j360 occupies **3.60 GB**, a reduction of **73.5%** in decimal bytes. These are file sizes. GPU memory use depends on the device, driver and other applications.

## What reached the screen?

Five warm chats on a single NVIDIA RTX 4050 Laptop GPU averaged **18.6 visible tokens/s** across the full request times. The model also generated internal tokens before showing an answer. The first visible text appeared after a median of **5.21 seconds**. All five chats reached a complete final response.

| Measurement | Result | What was counted |
|---|---:|---|
| Warm chat decoding | 80.3 tokens/s | All generated tokens after the first token of each of five requests |
| Sustained decoding | 86.4 tokens/s | 11,254 decoded tokens in 130.33 seconds over eight longer requests |
| Peak device memory during warm chat | 3.95 GB | Total device use, including the driver and other applications |
| Original file | 13,579,677,592 bytes | Publisher’s post-trained checkpoint |
| j360 file | 3,603,403,264 bytes | Windows release, including its header |

The two decoding rates exclude prompt processing and include internal reasoning. The sustained run used four different prompts twice, without a cached prefix, with up to 2,048 new tokens each. Six of eight requests reached the end token. Throughput includes incomplete requests. The laptop ran Windows x64 on AC power with 32 GB of system RAM, one request at a time.

## How did the answers compare?

The primary test averaged two equally weighted sections. It used the same items for both models. The original ran with the publisher’s implementation on an NVIDIA L4. j360 ran on the Windows laptop. Differences in execution can affect the answers.

| Test | Original | j360 |
|---|---:|---:|
| Forced choice, reasoning disabled | 40 / 96 | 41 / 96 |
| Generated answers, low reasoning | 12 / 32 | 10 / 32 |
| Equal-weight score | 39.58% | 36.98% |
| Separate ARC-Challenge choice subset | 134 / 192 | 133 / 192 |

**93.4%** is the ratio of the two equal-weight scores, 71 / 76. The absolute difference was **−2.60 percentage points**. The 95% paired bootstrap interval for that ratio was **76.8% to 111.9%** across 10,000 resamples within categories. The small test leaves considerable uncertainty about performance on other tasks.

For each choice, the evaluator picked the highest-scoring letter from A through D. Generated responses had a budget of 384 new tokens including reasoning, with greedy decoding. Missing stop tokens, malformed responses and incorrect answers counted as misses. The ARC subset was scored separately and may overlap with pretraining data.

These are project measurements from the Windows build before repackaging. The weight payload is unchanged. The public package has a new header and precompiled GPU kernels. We checked the repackaged application separately with a short local inference test. The complete benchmark suite has not been rerun on this package. The private test items are outside this release.
