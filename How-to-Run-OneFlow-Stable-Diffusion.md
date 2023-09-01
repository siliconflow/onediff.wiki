## Prerequisite

- NVIDIA driver with CUDA 11 support

## Using Docker

```bash
docker run --rm -it \
  --gpus all --ipc=host --ulimit memlock=-1 --ulimit stack=67108864 \
  -v ${HF_HOME}:${HF_HOME} \
  -v ${PWD}:${PWD} \
  -w ${PWD} \
  -e HF_HOME=${HF_HOME} \
  -e HUGGING_FACE_HUB_TOKEN=${HUGGING_FACE_HUB_TOKEN} \
  oneflowinc/onediff:cu117 \
  python3 -m onediff.demo # --prompt "a photo of an astronaut riding a horse on mars"
```

- `HF_HOME` is where the models is cached, usually: `$HOME/.cache/huggingface`
- You need to register to get a token
- cu116, cu118 also supported

## Without Docker

### Install OneFlow

- (Optional) If you are in China, consider setting up a pip mirror to speed up the download

```bash
python3 -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

- Install oneflow

```bash
python3 -m pip install --pre oneflow -f https://oneflow-staging.oss-cn-beijing.aliyuncs.com/branch/master/cu117
```

### Install transformers and diffusers

```bash
python3 -m pip install "torch" "transformers==4.27.1" "diffusers[torch]==0.15.1"
```

### OneFlow's backend of diffusers and run demo

```bash
python3 -m pip uninstall accelerate -y
python3 -m pip install onediff
python3 -m onediff.demo
```

### Notes

- You need to register a Hugging Face account token and login with `huggingface-cli login`

```bash
python3 -m pip install huggingface_hub
```

- If no command available in the PATH, it might be in the `$HOME/.local/bin`

```bash
 ~/.local/bin/huggingface-cli login
```

## Examples

- To run fp16 version:

  ```python
  import oneflow as flow

  flow.mock_torch.enable()
  from onediff import OneFlowStableDiffusionPipeline

  pipe = OneFlowStableDiffusionPipeline.from_pretrained(
      "CompVis/stable-diffusion-v1-4",
      use_auth_token=True,
      revision="fp16",
      torch_dtype=flow.float16,
  )

  pipe = pipe.to("cuda")

  prompt = "a photo of an astronaut riding a horse on mars"
  with flow.autocast("cuda"):
      images = pipe(prompt).images
      for i, image in enumerate(images):
          image.save(f"{prompt}-of-{i}.png")
  ```

- Run only 20 inference steps with a DPMSolver scheduler

  ```python
  import oneflow as flow

  flow.mock_torch.enable()
  from diffusers import DPMSolverMultistepScheduler
  from onediff import OneFlowStableDiffusionPipeline

  model_id = "CompVis/stable-diffusion-v1-4"

  dpm_solver = DPMSolverMultistepScheduler.from_config(model_id, subfolder="scheduler")

  pipe = OneFlowStableDiffusionPipeline.from_pretrained(
      model_id,
      use_auth_token=True,
      revision="fp16",
      torch_dtype=flow.float16,
      scheduler=dpm_solver
  )

  pipe = pipe.to("cuda")

  prompt = "a photo of an astronaut riding a horse on mars"
  with flow.autocast("cuda"):
      images = pipe(prompt, num_inference_steps=20).images
      for i, image in enumerate(images):
          image.save(f"{prompt}-of-{i}.png")
  ```

- Run Stable Diffusion 2.0

  ```python
  import oneflow as flow
  flow.mock_torch.enable()

  from diffusers import EulerDiscreteScheduler
  from onediff import OneFlowStableDiffusionPipeline

  model_id = "stabilityai/stable-diffusion-2"
  # Use the Euler scheduler here instead
  scheduler = EulerDiscreteScheduler.from_pretrained(model_id, subfolder="scheduler")
  pipe = OneFlowStableDiffusionPipeline.from_pretrained(
      model_id, scheduler=scheduler, revision="fp16", torch_dtype=flow.float16
  )
  pipe = pipe.to("cuda")

  prompt = "a photo of an astronaut riding a horse on mars"
  image = pipe(prompt, height=768, width=768).images[0]

  image.save("astronaut_rides_horse.png")
  ```

- Run AltDiffusion

  ```python
  import oneflow as flow

  flow.mock_torch.enable()
  from onediff import OneFlowAltDiffusionPipeline


  pipe = OneFlowAltDiffusionPipeline.from_pretrained("BAAI/AltDiffusion-m9", torch_dtype=flow.float16)
  pipe = pipe.to("cuda")
  prompt = "黑暗精灵公主，非常详细，幻想，非常详细，数字绘画，概念艺术，敏锐的焦点，插图"
  with flow.autocast("cuda"):
      images = pipe(prompt).images
      for i, image in enumerate(images):
          image.save(f"{prompt}-of-{i}.png")
  ```

- Run Taiyi Stable Diffusion (**This hasn't been ported to mock version**)

  ```python
  import oneflow as torch
  from diffusers import OneFlowStableDiffusionPipeline as StableDiffusionPipeline

  pipe = StableDiffusionPipeline.from_pretrained(
    "IDEA-CCNL/Taiyi-Stable-Diffusion-1B-Chinese-v0.1",
    torch_dtype=torch.float16,)
  pipe.to('cuda')

  prompt = '飞流直下三千尺，水墨画。'
  image = pipe(prompt, guidance_scale=7.5).images[0]
  image.save(f"飞流.png")
  ```

## Deep dive

[Optimization for Multi-Resolution Picture](https://github.com/Oneflow-Inc/diffusers/wiki/Optimization-for-Multi-Resolution-Picture)

## Benchmark

- [benchmarks in onediff repo](https://github.com/Oneflow-Inc/diffusers/tree/main/benchmarks)
- [diffusion-benchmark repo](https://github.com/Oneflow-Inc/diffusion-benchmark)
