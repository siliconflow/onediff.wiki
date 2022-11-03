## 使用 Docker

```bash
docker run --rm -it \
  --gpus all --ipc=host --ulimit memlock=-1 --ulimit stack=67108864 \
  -v ${HF_HOME}:${HF_HOME} \ # HF_HOME is where the models is cached, usually: ~/.cache/huggingface
  -v ${PWD}:${PWD} \
  -w ${PWD} \
  -e HF_HOME=${HF_HOME} \
  -e HUGGING_FACE_HUB_TOKEN=${HUGGING_FACE_HUB_TOKEN} \ # you need register to get a token and agree to the terms to get the access to Stable Diffusion
  oneflowinc/oneflow-sd:cu112 \ # cu116, cu118 also supported
  python3 /demos/oneflow-t2i.py # --prompt "a photo of an astronaut riding a horse on mars"
```

## 不使用 Docker
### 安装 OneFlow
```bash
python3 -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
python3 -m pip install --pre oneflow -f https://staging.oneflow.info/branch/release/debug-sd/cu112
```
### diffusers 仓库

```bash
git clone https://github.com/Oneflow-Inc/diffusers.git
```

### 安装 (注意这里的 oneflow 和前后的方括号都是有意义的，不可以省略)

```
python3 -m pip install -e .[oneflow]
```

### transformers 仓库

```bash
git clone  https://github.com/Oneflow-Inc/transformers.git
```

### 安装 

```
python3 -m pip install -e .
```

### 注意事项

- 因为 stable diffusion 模型取得前要签署一个协议。所以需要注册一个 hugging face 账户然后在网页签协议，之后取得 token 用 `huggingface-cli login` 登陆
```bash
python3 -m pip install huggingface_hub
```
- 如果命令找不到，可能会在 home 下
```bash
 ~/.local/bin/huggingface-cli login
```
### 运行

- 模型会自动下载，也会自动加载 torch 版本的模型到 oneflow
- 运行 fp16 版本
```python
import oneflow as torch
from diffusers import OneFlowStableDiffusionPipeline

pipe = OneFlowStableDiffusionPipeline.from_pretrained(
    "CompVis/stable-diffusion-v1-4",
    use_auth_token=True,
    revision="fp16",
    torch_dtype=torch.float16,
)

pipe = pipe.to("cuda")

prompt = "a photo of an astronaut riding a horse on mars"
with torch.autocast("cuda"):
    images = pipe(prompt).images
    for i, image in enumerate(images):
        image.save(f"{prompt}-of-{i}.png")
```