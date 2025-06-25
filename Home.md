# Wiki for DeepCompile

## RPs

* [Fix ZeRO stage 1 and add stage 2 support with DeepCompile](https://github.com/deepspeedai/DeepSpeed/pull/7366)
* [Improve coverage of DeepCompile](https://github.com/deepspeedai/DeepSpeed/pull/7386)
* [MERGED] [Bug fixes regarding symint](https://github.com/deepspeedai/DeepSpeed/pull/7243)
  * Supposed to solve [deepspeedai/DeepSpeed#7229](https://github.com/deepspeedai/DeepSpeed/issues/7229)
  * Tests throw an error, seems related to [deepspeedai/DeepSpeed#7311](https://github.com/deepspeedai/DeepSpeed/issues/7311)
  * [This commit](https://github.com/deepspeedai/DeepSpeed/pull/7243/commits/733257c07632b1f93c8bcab8fa270a4a5b8ac3c2) fixed the CI error

## Issues

* [deepspeedai/DeepSpeed#7228](https://github.com/deepspeedai/DeepSpeed/issues/7228)
* [deepspeedai/DeepSpeed#7229](https://github.com/deepspeedai/DeepSpeed/issues/7229)
* [deepspeedai/DeepSpeed#7311](https://github.com/deepspeedai/DeepSpeed/issues/7311)

## Tools

* [Compare losses, computation times, and memory usages](https://github.com/tohtana/ds_verify_loss)
* [Check compatibility with FlashAttention (OpenRLHF settings)](https://github.com/tohtana/actor_debug_compile)
* [Training with dynamic lengths and grad mode changes](https://github.com/tohtana/run_actor_only)
  * Useful to test recompilation
  * Mimic settings in OpenRLHF

## Features

* Reuse optimized graphs
* Optimize activation checkpointing
* Offload activations
