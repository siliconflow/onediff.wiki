## Benchmark
To run benchmarks, check out the [diffusion-benchmark repo](https://github.com/Oneflow-Inc/diffusion-benchmark)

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
  oneflowinc/oneflow-sd:cu117 \
  python3 /demos/oneflow-t2i.py # --prompt "a photo of an astronaut riding a horse on mars"
```

- `HF_HOME` is where the models is cached, usually: `$HOME/.cache/huggingface`
- You need to register to get a token
- cu116, cu118 also supported

## Without Docker

### Install OneFlow

- If you are in China, consider setting up a pip mirror to speed up the download

```bash
python3 -m pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

- Install oneflow

```bash
python3 -m pip install --pre oneflow -f https://staging.oneflow.info/branch/master/cu117
```

### Install transformers

```bash
python3 -m pip install "transformers>=4.26"
```

### Clone & install OneFlow's fork of diffusers

```bash
git clone https://github.com/Oneflow-Inc/diffusers.git
```

#### Install (Note that the `[oneflow]` can't be omitted, including the brackets)
Go to the OneFlow's fork of diffusers folder `diffusers`, run:

```
python3 -m pip install -e .[oneflow]
```

If you are using Colab, it is recommended to remove the `-e` here.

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

- Run only 20 inference steps with a DPMSolver scheduler

  ```python
  import oneflow as torch
  from diffusers import (
      OneFlowDPMSolverMultistepScheduler as DPMSolverMultistepScheduler,
      OneFlowStableDiffusionPipeline as StableDiffusionPipeline,
  )

  model_id = "CompVis/stable-diffusion-v1-4"

  dpm_solver = DPMSolverMultistepScheduler.from_config(model_id, subfolder="scheduler")

  pipe = StableDiffusionPipeline.from_pretrained(
      model_id,
      use_auth_token=True,
      revision="fp16",
      torch_dtype=torch.float16,
      scheduler=dpm_solver,
      num_inference_steps=20,
  )

  pipe = pipe.to("cuda")

  prompt = "a photo of an astronaut riding a horse on mars"
  with torch.autocast("cuda"):
      images = pipe(prompt).images
      for i, image in enumerate(images):
          image.save(f"{prompt}-of-{i}.png")
  ```

- Run Stable Diffusion 2.0

  ```python
  import oneflow as torch
  from diffusers import OneFlowStableDiffusionPipeline as StableDiffusionPipeline, OneFlowEulerDiscreteScheduler as EulerDiscreteScheduler
  model_id = "stabilityai/stable-diffusion-2"

  # Use the Euler scheduler here instead
  scheduler = EulerDiscreteScheduler.from_pretrained(model_id, subfolder="scheduler")
  pipe = StableDiffusionPipeline.from_pretrained(model_id, scheduler=scheduler, revision="fp16", torch_dtype=torch.float16)
  pipe = pipe.to("cuda")

  prompt = "a photo of an astronaut riding a horse on mars"
  image = pipe(prompt, height=768, width=768).images[0]

  image.save("astronaut_rides_horse.png")
  ```
- Run Taiyi Stable Diffusion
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
- Run AltDiffusion
  ```python
  import oneflow as torch
  from diffusers import OneFlowAltDiffusionPipeline as AltDiffusionPipeline, OneFlowDPMSolverMultistepScheduler as DPMSolverMultistepScheduler

  pipeline = AltDiffusionPipeline.from_pretrained(
    "BAAI/AltDiffusion-m9",
    torch_dtype=torch.float16,
  )
  pipeline = pipeline.to("cuda")
  pipeline.scheduler = DPMSolverMultistepScheduler.from_config(pipeline.scheduler.config)


  prompt = "黑暗精灵公主，非常详细，幻想，非常详细，数字绘画，概念艺术，敏锐的焦点，插图"
  image = pipeline(prompt, num_inference_steps=25).images[0]
  image.save(f"alt.png")
  ```

## Optimization for Multi-Resolution Picture
### Two sub-problems encountered by multi-size input(Multi-Resolution Picture)
When the stable diffusion task is actually deployed, it needs to support multi-shape inference. Currently, one graph for each shape is used to implement it. An actual user needs 9 types of input, corresponding to 9 graphs. There are two problems with using multiple graphs.

Problem 1, constant folding of the newly generated tensor, there is no sharing between multiple graphs, resulting in redundant overhead. For each graph whose input is different but otherwise the same, the compilation will perform constant folding, and the constant folding will calculate the constants that have nothing to do with the input at compile time, so that there is no need to calculate at runtime. The problem is that a new tensor will be generated, and if each graph generates its own new tensor, there will be redundancy between multiple graphs.

Problem 2, there are multiple graphs, and the compilation is started when the online service is launched, which takes a long time. The user reported that the cpu of the online machine is relatively weak, and the compilation is slow. They hope that the offline compilation can be done well, and it can be directly loaded and used online. Because the compilation is triggered by the predictive interface, stable diffusion unet compiles 9 graphs (6.5s each, 58.5s in total) and executes 9 input inferences, with a total time of about 150s (tested on oneflow 15 machine).

## Currently added solutions
For problem 1, multiple graphs share the pass-optimized graph and constant folded parameters. For the 9 kinds of inputs of stable diffusion, enabling sharing can save nearly half of the video memory overhead, and save 28% of the compilation time for each graph.

For problem 2, offline compilation is supported, and the runtime state such as the execution plan after graph compilation is saved. After compiling once, all online services can load the compilation results and use them. Using graph loading, stable diffusion unet loads 9 graphs, each less than 1s, a total of about 8s, while it took 150s before.

The above methods **applicable to scenarios where the input shape of online reasoning is limited** can significantly reduce GPU memory and compilation time. Suitable for optimizing online services that are limited to a few input sizes.

## Instructions for usage
### Update the next few versions with dependencies:
#### Update OneFlow

  - Nightly
    ```
    python3 -m pip install --pre oneflow -f https://staging.oneflow.info/branch/master/[PLATFORM]
    ```
  - All available `[PLATFORM]`:
    | Platform |CUDA Driver Version| Supported GPUs |
    |---|---|---|
    | cu117 | >= 450.80.02 | GTX 10xx, RTX 20xx, A100, RTX 30xx |
    | cu102 | >= 440.33 | GTX 10xx, RTX 20xx |
    | cpu | N/A | N/A |

#### Update transformers
Delete the local folder which contains the oneflow fork of transformers, directly use the official transformers

```
python3 -m pip install transformers>=4.26
```
#### Update diffusers
```
cd diffusers

git checkout oneflow-fork

git pull origin oneflow-fork

python3 -m pip install -e .[oneflow]
```

After updating oneflow/transformers/diffusers, you can run the test:
```
python3 diffusers/tests/test_pipelines_oneflow_graph_load.py
```

- https://github.com/Oneflow-Inc/diffusers/pull/83#issuecomment-1413122072
- https://github.com/Oneflow-Inc/diffusers/issues/98
- https://github.com/Oneflow-Inc/diffusers/wiki/How-to-Run-OneFlow-Stable-Diffusion

### Compile and share between graphs with different input shapes but the same parameters
Just turn on `pipe.enable_graph_share_mem()`;

After opening, multiple graphs with different input shapes but the same parameters can be shared:
- Compile pass optimization results;
- Constant folded parameters;

This can save memory and compile time;

In addition, sorting the input shape from large to small to trigger graph compilation can make the memory-sharing effect of the activation part better and further reduce the memory.


### How to load the compiled result of graph
#### Compile and save graph
- Turn on `pipe.enable_save_graph()`;
- Call pipe to generate images, which will trigger compilation and cache the compilation results;
- Call `pipe.save_graph(graph_save_path)` to save the graph, and the cached compilation results will be saved at this time; note that the graph_save_path folder needs to already exist;

The graph cached under the graph cache of the previous pipe is stored under graph_save_path;

#### Load the graph and use
- Execute `pipe.load_graph(graph_save_path, compile_unet=True, compile_vae=True)`, the previously saved cache will be restored

In this way, the previously saved graph is loaded into the graph cache of the pipe, and when the pipe is called for reasoning later, it will hit the cache of the graph, thus avoiding compilation;

### Here is a test case
You can run through to verify this feature: https://github.com/Oneflow-Inc/diffusers/blob/oneflow-fork/tests/test_pipelines_oneflow_graph_load.py