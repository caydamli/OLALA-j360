# j360 for Windows

This runtime opens a local browser chat with the **j360.ola** release file. The model is a separate download. This build uses precompiled NVIDIA kernels and CPython 3.11 bytecode.

## Before you start

Use Windows x64, CPython 3.11 x64, a recent NVIDIA driver and AC power. The test machine had an RTX 4050 Laptop GPU with 6 GB of VRAM and 32 GB of system RAM. Leave several GB of RAM available and close other GPU-intensive applications. Allow space for both the 3.60 GB model and the Python environment.

We tested the **sm_89** build on the RTX 4050 Laptop GPU. The archive also includes kernels for sm_75, sm_80, sm_86, sm_90, sm_100 and sm_120. These additional builds were compiled but have not been tested on those GPUs. This release has no CPU-only mode. You can check the first NVIDIA device in PowerShell with `nvidia-smi --query-gpu=name,compute_cap --format=csv`. A capability of 8.9 corresponds to sm_89.

## Start a chat

1. Extract the entire ZIP into a writable local folder. Leave the file structure intact. Copy **j360.ola** next to **Talk to j360.cmd**. Only this release’s model file works here.
2. Run **Setup.cmd** once. It creates a private `.venv` in the same folder and installs packages from PyPI. The setup check loads the tokenizer. It requires no model or GPU allocation. If the Python dependencies are already installed in Python 3.11, you can launch directly.
3. Double-click **Talk to j360.cmd**. Keep the console open. A local page opens at a random port on 127.0.0.1. You can open the address printed in the console if needed.
4. Send a short question. The first request checks the model and prepares the GPU. Use Enter to send, Shift + Enter for a line break and the power icon to exit.

## Verify the model

The expected file size is **3,603,403,264 bytes**. The SHA-256 for this edition is

```text
9ba70cf01b8b664d25cdb8ac0d2e8d29c5639f2d98d8f671011d4d8e76e4c50b
```

Open PowerShell in the extracted folder. The first command checks the runtime and weights. The second runs a short local prompt. The third opens an interactive terminal.

```powershell
& '.\Talk to j360.cmd' --verify
& '.\Talk to j360.cmd' --ask 'What is the sum of 18 and 24? Reply with only the number.' --tokens 1024
& '.\Talk to j360.cmd' --terminal
```

Use `/new` or `/quit` in the terminal. The Windows application checks its original files against FILES.sha256, so keep local edits in a separate copy. Checksums help detect file changes. Get the expected checksum from a trusted copy of the project page.

## If something goes wrong

- **Missing Python or import error.** Check that Python 3.11 x64 is installed, then run Setup.cmd. A different Python minor version cannot load this build.
- **Missing model or checksum failure.** Check that Windows did not add a second extension. Confirm the file size and download a matching pair again if needed. Older builds with the same model name have a different header.
- **No compatible GPU or driver.** Check the device capability and driver. This application uses the first NVIDIA device and needs functioning CUDA and NVML driver libraries. There is no separate PyTorch or CUDA Toolkit installation step.
- **GPU busy, memory limit or temperature stop.** End other j360 sessions. Wait for the laptop to cool, connect AC power and try again. Device usage includes other programs. The application checks a 5 GB device-wide budget and stops at 84 °C. Leave these guards enabled.
- **The model stops before answering.** Start a fresh conversation or shorten the question. The default 2,048 generated tokens include reasoning. The overall 4,096-token context includes the system prompt, conversation and answer.

## Terms

Read [LICENSE](LICENSE), [NOTICE](NOTICE), [upstream license](LICENSE-Apache-2.0.txt) and [origin and changes](MODIFICATIONS.md). The [j360 project](https://github.com/caydamli/OLALA-j360) welcomes voluntary credit.
