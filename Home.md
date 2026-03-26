
platform: PC, with two GPU (NVIDIA GeForce RTX 2080 Ti, VRAM 11.0 GB), and muili-core CPU (36 cores i9, and 128GB RAM)\
Ubuntu on WSL2 (Win10)\
setup and test\
check system environment:\
`nvidia-smi`

install CUDA\
`pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`\
receive error:\
ERROR: Package 'typing-extensions' requires a different Python: 3.8.10 not in '>=3.9'

install Miniconda\
`bash Miniconda3-latest-Linux-x86_64.sh`\
`eval "$(/home/th/miniconda3/bin/conda shell.bash hook)"`\
`conda init`\
`(reboot)`

install CUDA\
`conda create -n cuda_nanogpt python=3.11`\
`pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`\
`pip install requests transformers datasets tiktoken wandb tqdm`

testing cuda (python)\
`import torch`\
`print(torch.cuda.is_available())`\
`print(torch.cuda.device_count())`\
`(report True and 2)`

download nanoGPT, testing
`python data/shakespeare_char/prepare.py`

