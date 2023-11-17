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
    -v /path/to/comfyui/models/loras:/app/ComfyUI/models/loras \
    oneflowinc/comfyui-onediff:latest python /app/ComfyUI/main.py
```

**NOTE** 

- We have preloaded some models within the Docker image, with their respective paths being `/app/ComfyUI/models/unet_int8/unet_int8`, `/app/ComfyUI/models/loras/watercolor_v1_sdxl_lora.safetensors`. Please be cautious not to overwrite it due to mapping paths if you want use them.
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

In the menu's section "Add Node/utils", there is a "Model Speed Up" Node that takes a MODEL as input and outputs an accelerated model.

![image](https://github.com/Oneflow-Inc/diffusers/assets/3351623/784ab227-c7c6-4a84-95e4-8b4f76ffb50e)

## Related Workflows

**Load the screenshot images below in ComfyUI to try the workflow**

### SDXL Workflow (ComfyUI default workflow)

![onediff-sdxl-workflow](https://github.com/Oneflow-Inc/diffusers/assets/3351623/65901b03-f925-48fd-b09f-0d2db025b3ac)


### LoRA


![lora-onediff](https://github.com/Oneflow-Inc/diffusers/assets/3351623/70010c56-779a-4300-8948-976dc77260c7)


### OneDiff Enterprise Compared with Origin ComfyUI 

![onediff-pro](https://github.com/Oneflow-Inc/diffusers/assets/3351623/51fa7d9c-a031-484b-a9a3-898e7f3a7dd8)

