# academia user guide

**academia** trains small language models. It fine-tunes a base model on your chat examples,
answers test cases with the weights it made, and checks a training file before a run spends a GPU
on it. It can also pretrain a tiny model from text alone.

academia is a server of the Model Context Protocol (MCP). It ships as a container image. Any MCP
client can call it: Claude Code, Codex, or a program of your own. This guide uses it **alone**,
with no drome.

## What it needs

- **A Linux machine** (x86_64) with containerd.
- **The image for your hardware**: `academia:0.10.1` for an Intel Arc GPU, or
  `academia:0.10.1-cuda` for an NVIDIA GPU. Each is a download of about 2.6 GB (2.9 GB for
  NVIDIA).
- **A GPU or the CPU.** Training on the CPU is slow, but needs nothing more. The NVIDIA image is
  built and starts, but it has not yet trained on an NVIDIA GPU.
- **An MCP client** to call the server. This guide uses Claude Code.

## The pages

| Page | What it says |
|---|---|
| [Installation](Installation) | Get the image, check it, import it. |
| [Without drome](Without-drome) | Start the server alone, on a GPU or the CPU, and connect a client. |
| [Tutorial](Tutorial) | Train a small model to sort support messages, and compare it with the untrained one. |
| [Tools](Tools) | The six tools and four commands, in short. |
| [Troubleshooting](Troubleshooting) | Refusals, failures and common problems (still to be written). |

## With drome

drome installs academia as a tool, and adds tests, rules and an adoption step around each
training. The same training as this guide's tutorial, run through drome, is
[drome's tutorial 4](https://github.com/juanpons/drome/wiki/Tutorials#4-train-a-small-model-with-academia).
