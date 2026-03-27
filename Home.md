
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

download nanoGPT, testing\
`python data/shakespeare_char/prepare.py`\

length of dataset in characters: 1,115,394\
all the unique characters:\
 !$&',-.3:;?ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz


vocab size: 65\
train has 1,003,854 tokens\
val has 111,540 tokens\
(cuda_nanogpt) th@DESKTOP-ECHBTO0:/mnt/g/nanogpt2026/nanoGPT$ python train.py config/train_shakespeare_char.py\
Overriding config with config/train_shakespeare_char.py:\
train a miniature character-level shakespeare model\
good for debugging and playing on macbooks and such\
out_dir = 'out-shakespeare-char'\
eval_interval = 250 # keep frequent because we'll overfit\
eval_iters = 200\
log_interval = 10 # don't print too too often\

we expect to overfit on this small dataset, so only save when val improves\
always_save_checkpoint = False\
wandb_log = False # override via command line if you like\
wandb_project = 'shakespeare-char'\
wandb_run_name = 'mini-gpt'\

dataset = 'shakespeare_char'\
gradient_accumulation_steps = 1\
batch_size = 64\
block_size = 256 # context of up to 256 previous characters\
baby GPT model :)\
n_layer = 6\
n_head = 6\
n_embd = 384\
dropout = 0.2\

learning_rate = 1e-3 # with baby networks can afford to go a bit higher\
max_iters = 5000\
lr_decay_iters = 5000 # make equal to max_iters usually\
min_lr = 1e-4 # learning_rate / 10 usually\
beta2 = 0.99 # make a bit bigger because number of tokens per iter is small\

warmup_iters = 100 # not super necessary potentially\

on macbook also add\
device = 'cpu'  # run on cpu only\
compile = False # do not torch compile the model\

tokens per iteration will be: 16,384\
found vocab_size = 65 (inside data/shakespeare_char/meta.pkl)\
Initializing a new model from scratch\
number of parameters: 10.65M\
\
iter 950: loss 1.3518, time 520.42ms, mfu 0.68%\
iter 960: loss 1.3605, time 539.43ms, mfu 0.68%\
iter 970: loss 1.3560, time 555.75ms, mfu 0.68%\
iter 980: loss 1.3534, time 536.53ms, mfu 0.68%\
iter 990: loss 1.3379, time 509.74ms, mfu 0.68%\
[1]+  Stopped                 python train.py config/train_shakespeare_char.py\
(stopped by user)\

check results:\
(cuda_nanogpt) th@DESKTOP-ECHBTO0:/mnt/g/nanogpt2026/nanoGPT$ python sample.py --out_dir=out-shakespeare-char\
Overriding: out_dir = out-shakespeare-char\
number of parameters: 10.65M\
Loading meta from data/shakespeare_char/meta.pkl...\

WARWICK:\
And comfort, and, but being my beaute.\

KING RICHARD III:\
Farewell, unquit the friends of endred,\
And that a wizner heavens more in her than well\
Which in tell their latise is overs, and the news is want\
Well not the duke of my heart that are plaw you:\
That I may patiently home like to thee more not when evily, wheth your fair eyes,\
As if the enform\
To kindness for I am; if he must not may poot for dear?\

KING RICHARD III:\
Well, say advance is a forth in the reasoney, repust have for th\
---------------\
