<img src="mark.svg" alt="" width="58">

# j360 · Local chat for Windows

Run a **3.60 GB** edition of [Olala v1.0 mini 7A1B](https://huggingface.co/OVHaiLLM/Olala-v1.0-mini-7A1B) on a Windows laptop with an NVIDIA GPU. The app opens in your browser and runs the model on the same computer. After setup, you can disconnect from the internet.

[Windows runtime](./j360-windows-x64.zip) · [Model weights on Hugging Face](https://huggingface.co/caydamli/OLALA-j360) · [Measurements](BENCHMARKS.md) · [License](LICENSE)

## Try it

1. Use 64-bit Windows, 64-bit **Python 3.11** and an NVIDIA GPU with a compatible driver. We tested on an RTX 4050 Laptop GPU with 6 GB of VRAM and 32 GB of system memory. Keep the laptop plugged in.
2. Extract **j360-windows-x64.zip**. Download **j360.ola** from the OLALA-j360 model page that links back to this repository. The model file is 3,603,403,264 bytes. Check its SHA-256 against [SHA256SUMS.txt](SHA256SUMS.txt).
3. Put **j360.ola** in the extracted folder next to **Talk to j360.cmd**. Run **Setup.cmd** once. It creates a local Python environment and installs the dependencies from PyPI.
4. Double-click **Talk to j360.cmd**. Try “What is the sum of 18 and 24? Reply with only the number.” The first message loads and checks the weights.

To end the session and free GPU memory, use the power icon. Closing the browser tab alone can leave the local server running. See [Windows instructions](WINDOWS.md) for console mode, compatibility and troubleshooting.

## What to expect

On our laptop, five warm chats produced **18.6 visible tokens per second** across total request time. The median wait for the first visible text was **5.21 seconds**. Sustained decoding reached **86.4 tokens per second** in a separate test that counted internal reasoning too.

| Project diagnostic | Original | j360 |
|---|---:|---:|
| Weight file | 13.58 GB | 3.60 GB |
| Choice questions | 40 / 96 | 41 / 96 |
| Generated answers | 12 / 32 | 10 / 32 |
| Equal-weight score | 39.58% | 36.98% |

The j360 score was **93.4% of the original score** on this particular test. See the [test conditions and uncertainty](BENCHMARKS.md) before comparing these figures with other results.

The 4,096-token limit covers the system prompt, conversation and generated tokens together. Short questions work best. Replies can be wrong or incomplete. The app does not execute generated code or call tools. It keeps chat in the current page and sends messages only to its local server. It writes no chat log and includes no usage tracking.

## Credit and use

OVH LLM SAS trained the original model. j360 is an independent Windows release. See [origin and changes](MODIFICATIONS.md) and [upstream credits](NOTICE).

If you publish something built with j360, a link back here would be appreciated. If you feel like sharing what you made, we’d love to hear about it. A public shout-out is optional. GitHub’s **Cite this repository** button provides a ready-to-use citation.

**License scope.** The [j360 Community License v1.0](LICENSE) permits personal, research and commercial use subject to its terms. It grants no rights in the project’s own covered contributions to Anthropic, PBC or parties acting on its behalf, as defined in section 3. Upstream components retain their [Apache 2.0 terms](LICENSE-Apache-2.0.txt).
