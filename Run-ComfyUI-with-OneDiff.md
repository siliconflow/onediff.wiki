## Download the Image

Run the following command to download the pre-installed image of OneDiff Enterprise Edition with ComfyUI:

```bash
docker pull oneflowinc/comfyui-onediff:latest
```

## Run the Image

```bash
docker run -it --shm-size=8G -P --privileged --runtime=nvidia --rm \
    --gpus all --network host \
    -v /path/to/comfyui/models/checkpoints:/app/ComfyUI/models/checkpoints \
    oneflowinc/comfyui-onediff:latest python /app/ComfyUI/main.py
```

**NOTE** 

- We have preloaded some models within the Docker image, with their respective paths being `/app/ComfyUI/models/unet_int8/unet_int8`, `/app/ComfyUI/models/loras/watercolor_v1_sdxl_lora.safetensors`. Please be cautious not to overwrite it due to mapping paths if you want to use them.
- The directory structure of `/app/ComfyUI/models` within the docker image should follow the structure of [ComfyUI/models](https://github.com/comfyanonymous/ComfyUI/tree/master/models) which means:

```text
models/
├── checkpoints
├── clip
├── clip_vision
├── configs
├── controlnet
├── diffusers
├── embeddings
├── gligen
├── hypernetworks
├── loras
├── style_models
├── unet
├── upscale_models
├── vae
└── vae_approx
```

## How to Use

Please refer to [OneDiff Nodes README](https://github.com/Oneflow-Inc/onediff/blob/main/onediff_comfy_nodes/README.md#nodes-usage).

