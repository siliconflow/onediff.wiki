## Performance 🚀 
https://github.com/Oneflow-Inc/diffusers#performance

## New Features :gift:
- New support for SDXL and SD2.1 
  - [Performance](https://github.com/Oneflow-Inc/diffusers#performance)
  - [SDXL](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image_sdxl.py#L16) 
  - [SD2.1](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image.py#L30C10-L30C10)
- Convert PyTorch models like UNet to an OneFlow graph with one function
  - [oneflow_compile](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image_sdxl.py#L53)
- Enable multi-resolution input with the same compiled model
  - [The Multi graph way](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image_sdxl_save_load.py#L65)
  - [The Single graph way](https://github.com/Oneflow-Inc/diffusers#business-inquiry)
- Save/load/change device of the compiled graph
  - [Save and Load](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image_sdxl_save_load.py#L76)
  - [Change device to do multi-process serving](https://github.com/Oneflow-Inc/diffusers/blob/a38c5ea475c07b4527981ec5723ccac083ed0a9c/examples/text_to_image_sdxl_mp_load.py#L52)

## Installation Guide 🛠️ 
Please refer to the [README](https://github.com/Oneflow-Inc/diffusers/tree/main#oneflow-diffusers).

## Demo :cookie:

<details open>
<summary> demo.py </summary>

```python
import torch
# import oneflow as flow
from pathlib import Path
from onediff.infer_compiler import oneflow_compile
from diffusers import StableDiffusionXLPipeline


# Configuration
pretrained_model_name_or_path = "/share_nfs/hf_models/stable-diffusion-xl-base-1.0" # Please replace with your model path
prompt = "A little white cat playing on the sea floor, the sun shining in, swimming some beautiful Colorful goldfish, bubbles，by Yang J, pixiv contest winner, furry art, falling star on the background, bubbly underwater scenery, the cutest kitten ever, beautiful avatar pictures"
saved_image = "sdxl-base-out.png"
file_name = "unet_compiled"

pipe = StableDiffusionXLPipeline.from_pretrained(
    pretrained_model_name_or_path,
    torch_dtype=torch.float16,
    variant="fp16",
    use_safetensors=True,
)
pipe.to("cuda")

pipe.unet = oneflow_compile(pipe.unet)
if Path(file_name).exists():
    print(f"Loading the compiled graph from {file_name}...")
    pipe.unet.warmup_with_load(file_name)


image = pipe(prompt).images[0]
print(f"Saved the image to {saved_image}.")
image.save(saved_image)

if not Path(file_name).exists():
    pipe.unet.save_graph(file_name)
    print(f"Saved the compiled graph to {file_name}.")

```

</details>

To test compiling and saving the UNet model, run the following command:

```shell
python demo.py && python demo.py
# First: Compile and save the UNet model
# Second: Load the compiled UNet model
```

<details open>
<summary> Output: sdxl-base-out.png </summary>
<img src="https://github.com/Oneflow-Inc/diffusers/assets/5133557/ccdd110b-079b-44bd-8d11-72cfe1114bab" width = "300" height = "300" alt="sdxl-base-out.png" align=center />
</details>

