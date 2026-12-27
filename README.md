# FlashAttention: an interactive tutorial

A visual, roughly 15-minute guide to how GPUs compute exact attention in small tiles without storing the full attention matrix. Explore the math and memory intuition behind FlashAttention.

**[Open the tutorial](https://haomin1996.github.io/flashattention/)**

## What you'll learn

Explore how queries, keys and values produce attention outputs; how stable online softmax updates the computation as tiles arrive; and how tiling and GPU memory movement make exact attention more efficient. The guide also connects these ideas to a GPU kernel.

## How to use the guide

Start with the overview animation: switch between standard attention and FlashAttention, toggle the causal mask, and use the playback controls to step through the computation. Then follow the Attention, Online softmax, Tiling and GPU kernel sections, and finish with the quiz. The navigation also includes a glossary.

Familiarity with basic matrix multiplication and softmax is helpful, but the guide introduces the attention concepts it uses.

## Run locally

Download or clone this repository and open `index.html` in a modern browser. The tutorial is a standalone HTML page; no GPU or installation is needed.

## Repository

`index.html` contains the interactive tutorial. `README.md` is this guide.

## Further reading

[FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)
