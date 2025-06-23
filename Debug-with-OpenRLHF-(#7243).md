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
git clone -b tohtana/dc_z1_no_sync git@github.com:deepspeedai/DeepSpeed.git
cd DeepSpeed
pip install -e .
```

# Run

Start Ray
```
ray start --head --node-ip-address 0.0.0.0 --num-gpus 8
```

Run
```
ray job submit --address=http://0.0.0.0:8265 \
   -- python3 -m openrlhf.cli.train_ppo_ray \
   --ref_num_nodes 1 \
   --ref_num_gpus_per_node 2 \
   --reward_num_nodes 1 \
   --reward_num_gpus_per_node 2 \
   --critic_num_nodes 1 \
   --critic_num_gpus_per_node 2 \
   --actor_num_nodes 1 \
   --actor_num_gpus_per_node 2 \
   --vllm_num_engines 4 \
   --vllm_tensor_parallel_size 1 \
   --colocate_critic_reward \
   --colocate_actor_ref \
   --pretrain meta-llama/Llama-3.2-1B-Instruct \
   --reward_pretrain meta-llama/Llama-3.2-1B-Instruct \
   --micro_train_batch_size 2 \
   --train_batch_size 16 \
   --micro_rollout_batch_size 4 \
   --rollout_batch_size 64 \
   --max_samples 1024 \
   --n_samples_per_prompt 1 \
   --bf16 \
   --max_epochs 2 \
   --prompt_max_len 1024 \
   --generate_max_len 1024 \
   --zero_stage 1 \
   --actor_learning_rate 5e-7 \
   --critic_learning_rate 9e-6 \
   --init_kl_coef 0.01 \
   --prompt_data OpenRLHF/prompt-collection-v0.1 \
   --input_key context_messages \
   --apply_chat_template \
   --normalize_reward \
   --overlap_comm \
   --packing_samples \
   --deepcompile \
   2>&1 | tee run.log

   # Enable flash attn
   #  --flash_attn \
```

You can use a [launcher script](https://gist.github.com/tohtana/c941c818ce6ed2654c4e2745cee7cfbc).

# Issues

* Flash Attention currently doesn't work with compiler
  * [Verification script](https://github.com/tohtana/actor_debug_compile)
  * We can check again when PyTorch or Flash Attention is updated

# Benchmark

Branches used
* OpenRLHF: [tohtana:tohtana/dc_pad_seq_dbg](https://github.com/tohtana/OpenRLHF/commit/846d734c776371f2b86f3d0a481182d1c34f767c)
  * Added sync for time measurement
  * Use SDPA when flash attention is specified with DeepCompile (See [verification results](https://github.com/tohtana/actor_debug_compile) for details)
* DeepSpeed: [tohtana/dc_z1_no_sync](https://github.com/deepspeedai/DeepSpeed/commit/b6c70f9212cff46d782a3da291fc6138cd8da8d3)

Conditions
- No Flash Attention / No DeepCompile (ppo_dc0_fa0_*)
- Flash Attention / No DeepCompile (ppo_dc1_fa0_*)
- SDPA / DeepCompile (ppo_dc1_fa1_*)

Forward time

![image](https://github.com/user-attachments/assets/3d8432e1-0c60-463e-a0d8-5ab762045be0)

Backward time

![image](https://github.com/user-attachments/assets/07aa2e05-1f79-47f4-a6d4-ff8d9100d805)

