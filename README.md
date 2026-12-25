<p align="center"><img src="assets/banner.svg" alt="Molten-Sun-0.5B for Agent Control by Sour Sun" width="100%"></p>

<p align="center"><a href="#get-started">Get started</a> · <a href="#whats-inside">What's inside</a> · <a href="#speed">Speed</a> · <a href="#credit-and-licence">Credit</a></p>

Molten is the tiny, light option in Agent Control. The goal: you ask for something, it looks at what is on screen and does it one step at a time. It runs on your own machine.

## Get started

1. Get the two files below from [Releases](../../releases/latest) (originally from [ggml-org's GGUF page](https://huggingface.co/ggml-org/SmolVLM2-500M-Video-Instruct-GGUF)).
2. Start them with [llama.cpp](https://github.com/ggml-org/llama.cpp):

```sh
llama-server -m SmolVLM2-500M-Video-Instruct-Q8_0.gguf --mmproj mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf -c 8192
```

3. Setup inside Agent Control, where you will pick **Molten-Sun-0.5B**, is on the way.

## What's inside

| File | What it is | Size |
|---|---|---|
| `SmolVLM2-500M-Video-Instruct-Q8_0.gguf` | the model, 8-bit (Q8_0) | 437 MB |
| `mmproj-SmolVLM2-500M-Video-Instruct-Q8_0.gguf` | lets it read screenshots | 109 MB |

<img src="assets/important.svg" width="830" alt="Important. This is a very small model. Expect wrong clicks, give it short, single tasks in English, and watch what it does. Do not use it for anything you cannot undo.">

## Speed

To be measured. We will post numbers with the PC they were measured on.

## Credit and licence

Molten-Sun-0.5B is **[SmolVLM2-500M-Video-Instruct](https://huggingface.co/HuggingFaceTB/SmolVLM2-500M-Video-Instruct)** by Hugging Face (HuggingFaceTB), in the Q8_0 GGUF published by **[ggml-org](https://huggingface.co/ggml-org/SmolVLM2-500M-Video-Instruct-GGUF)**. We did **not** train, fine-tune or change the weights. What Sour Sun is adding is the prompts and the harness around it.

The model is licensed under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).
