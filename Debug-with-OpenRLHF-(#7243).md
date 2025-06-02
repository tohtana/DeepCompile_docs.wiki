# Set up environment

PyTorch
```
pip3 install torch==2.7.0 torchvision torchaudio
```

vLLM
```
git clone -b tohtana/pt27 git@github.com:tohtana/vllm.git
cd vllm
pip install -e .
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
git clone -b tohtana/dc_fix_symint_input git@github.com:deepspeedai/DeepSpeed.git
cd DeepSpeed
pip install -e .
```
