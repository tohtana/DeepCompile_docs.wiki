# Set up environment

PyTorch
```
pip3 install torch==2.7.0 torchvision torchaudio
```

vLLM
```
git clone -b tohtana/pt27 git@github.com:tohtana/vllm.git
cd vllm
VLLM_USE_PRECOMPILED=1 pip install -e .
```

Ray
```
pip install -U "ray[data,train,tune,serve]"
```

OpenRLHF (modified for debugging)
```
git clone -b tohtana/dc_pad_seq_dbg git@github.com:tohtana/OpenRLHF.git
cd OpenRLHF
pip install -e .
```

DeepSpeed
```
git clone -b tohtana/dc_improve_z3_coverage git@github.com:deepspeedai/DeepSpeed.git
cd DeepSpeed
pip install -e .
```

# Run

You can use a [launcher script](https://gist.github.com/tohtana/c941c818ce6ed2654c4e2745cee7cfbc) for debugging. Example:

```
bash [SCRIPT_NAME] start -fa -dc
```

See the script for command line args.


# Issues

* We need to align sequence lengths across different ranks
  * Different lengths cause different graphs
  * Communication collectives can get stuck (This should happen even without DeepSpeed/DeepCompile)
  * Workaround: [Use DeepSpeed padding utility](https://github.com/tohtana/OpenRLHF/blob/846d734c776371f2b86f3d0a481182d1c34f767c/openrlhf/models/actor.py#L207)

* Flash Attention currently doesn't work with compiler when the mask is given for sequence packing
  * [Verification script](https://github.com/tohtana/actor_debug_compile)
  * We can check again when PyTorch or Flash Attention is updated

* Compilation takes a long time
  * Recompilation also happens several times
  * Need a feature to save/restore modified graph

# Benchmark

Branches used
* OpenRLHF: [tohtana:tohtana/dc_pad_seq_dbg](https://github.com/tohtana/OpenRLHF/commit/846d734c776371f2b86f3d0a481182d1c34f767c)
  * Added sync for time measurement
  * Use SDPA when flash attention is specified with DeepCompile (See [verification results](https://github.com/tohtana/actor_debug_compile) for details)
* DeepSpeed: [tohtana/dc_improve_z3_coverage](https://github.com/deepspeedai/DeepSpeed/compare/tohtana/dc_improve_z3_coverage)

Conditions
- Model: meta-llama/Llama-3.1-8B-Instruct/ 
- Micro batch size: 2
- GPUs: 4xH200
- Flash Attention / No DeepCompile (ppo_dc1_fa0_*) or SDPA / DeepCompile (ppo_dc1_fa1_*)

Forward time (ZeRO1)

![image](https://github.com/user-attachments/assets/58be7b00-862a-49d3-881a-2e16c8a29545)

Backward time (ZeRO1)

![image](https://github.com/user-attachments/assets/d1567dcb-2c58-4676-9d98-42aadbad8cb7)


Forward time (ZeRO3)

![image](https://github.com/user-attachments/assets/9edad8ef-d4ea-4eb6-bd71-9ec6c2a757d6)

Backward time (ZeRO3)

![image](https://github.com/user-attachments/assets/45bf56ae-275d-49e5-a109-eaa898575cb4)
