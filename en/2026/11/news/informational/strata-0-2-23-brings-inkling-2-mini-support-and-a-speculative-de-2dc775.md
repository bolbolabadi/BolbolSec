# Strata 0.2.23 Brings Inkling-2-Mini Support and a Speculative-Decoding Swap

![Strata 0.2.23 Brings Inkling-2-Mini Support and a Speculative-Decoding Swap](strata-0-2-23-brings-inkling-2-mini-support-and-a-speculative-de-2dc775.png)

## Overview

Strata, a desktop and command-line tool for running large language models locally, has shipped version 0.2.23. The release is centered on support for Inkling-2-Mini, an open-weight model from Thinking Machines Lab, and on inference throughput work that includes replacing the previous DSpark speculative decoder with DFlash 2.

From a security standpoint, nothing in the release notes describes a vulnerability. There is no CVE identifier, no advisory, no proof of concept, and no indication of unauthorized access or data disclosure. The significance of this release lies in local inference capability, hardware thresholds, and one reliability fix that touches a crash on Windows.

## What changed in Strata 0.2.23

- The Strata graphical interface and command-line tool both move to version 0.2.23.
- The Qwen inference engine updates to 0.1.70, fixing a startup crash on Windows.
- The NVIDIA Inkling inference engine updates to 0.1.71.
- Two new GGUF quantizations of Inkling-2-Mini are added: GSQ-RCO IQ3_S and Unsloth UD-Q4_K_XL.
- The native lossless model SQ-20 is updated to v2.
- The DFlash 2 speculative decoder replaces DSpark.
- Prompt-processing speed for the Inkling-2-Mini IQ3_S build improves substantially.

A packaging detail is worth flagging for anyone running more than one model. Beginning with this version, Inkling-2-Mini ships with its own engine file and an independent version number, so users running both Qwen-Flash-Next and Inkling-2-Mini need to install both engine files.

## The model itself

Inkling-2-Mini is released under the Apache 2.0 license. Thinking Machines Lab is the AI company founded by Mira Murati, previously OpenAI's chief technology officer.

Reported characteristics:

- 26.4 billion total parameters, with 3.4 billion activated and an effective 5.4 billion after recurrent computation
- Raw weights of roughly 20GB
- Text and image input, thinking mode, tool calls, Agent use, and programming support
- Context length up to 1 million tokens
- Native mixed precision combining NVFP4 and MXFP8

The architectural choice is a recurrent Transformer: a subset of model layers is reused, increasing the computation depth per token without adding a proportional amount of weight data. That is what keeps the model relatively compact for its stated capability level.

## Measured prompt-processing changes

The developer published 4096-token prompt-processing figures for Inkling-2-Mini IQ3_S before and after the update:

| Device | Before | After | Change |
| --- | --- | --- | --- |
| RTX 4090 | 1360 | 3721 | +174% |
| DGX Spark | 753 | 1450 | +93% |
| RTX A6000 | 315 | 1887 | +499% |
| Olares One | 1088 | 2395 | +120% |

The RTX A6000 figure is the headline: prompt ingestion moves to nearly six times its previous rate. These numbers describe prompt-processing throughput, which is not the same as token-generation speed, end-to-end latency, output quality, or resource consumption.

## Hardware thresholds and what the headline means

The reporting states that a quantized Inkling-2-Mini build fits entirely in the 12GB of VRAM on an RTX 3060, while a lossless-precision version runs on a 24GB card. The headline also references a 4GB minimum, but the excerpt does not spell out which quantization, runtime configuration, or off-loading arrangement backs that figure. It should not be read as evidence that the full roughly 20GB model, or the lossless build, runs inside 4GB of VRAM without significant memory tradeoffs.

## The one operational defect in scope

The Qwen inference engine 0.1.70 fixes a startup crash on Windows. It is the closest thing to a defect in the release, and the available material does not describe the root cause, the trigger conditions, which earlier versions were affected, whether a workaround existed, or whether the crash had any security dimension. It reads as a reliability fix.

## Security assessment

Quantization, speculative decoding, recurrent-layer reuse, and split engine packaging do not constitute vulnerabilities on their own. The described deployment model is local execution, and nothing in the source suggests that Strata or Inkling-2-Mini exposes a remote service by default, ships malicious code, or leaks data. Accordingly, this release carries no exploitability context: no attack primitive, no network listener, no privilege boundary crossed, no payload.

A genuine security review of this stack would still need to look at areas the source does not cover, including model-loading behavior, GGUF parser handling, how the inference engines are sandboxed, how tool-call and Agent execution is confined, whether download and signature verification cover the model and engine artifacts, and whether any locally bound interface ends up reachable beyond the host.

## Version reference

- Strata graphical interface and command-line tool: 0.2.23
- Qwen inference engine: 0.1.70
- NVIDIA Inkling inference engine: 0.1.71
- SQ-20 native lossless model: v2
- Inkling-2-Mini GGUF variants: GSQ-RCO IQ3_S, Unsloth UD-Q4_K_XL

Related releases tracked in the same series include 0.2.18, 0.2.10, 0.2.9, 0.2.8, 0.2.4, 0.2.3, 0.2.2, and 0.2. None of those is established by the source as carrying a security defect.


#Strata #Inkling-2-Mini #LocalLLM #GGUF #SpeculativeDecoding #ThinkingMachinesLab