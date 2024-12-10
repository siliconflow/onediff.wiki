# OneDiff Docs
## Guides
### Installation
 - https://github.com/siliconflow/onediff/tree/main?tab=readme-ov-file#installation

### Diffusers support
- SDXL
  - Compiler backend: oneflow
  - The maximum supported diffusers version number: 0.29.2
  - SDXL Base https://github.com/siliconflow/onediff/edit/main/onediff_diffusers_extensions/examples/text_to_image_sdxl.py
  - SDXL Quantization https://github.com/siliconflow/onediff/blob/main/README_ENTERPRISE.md#diffusers-sdxl
- Flux
  - Compiler backend: nexfort
  - The maximum supported diffusers version number: 0.30.0
  - Flux Base https://github.com/siliconflow/onediff/tree/main/onediff_diffusers_extensions/examples/flux#acceleration-with-onediff-community
  - Flux quantization https://github.com/siliconflow/onediff/tree/main/onediff_diffusers_extensions/examples/flux#acceleration-with-onediff-enterprisewith-quantization

### ComfyUI support
- SDXL 
  - Compiler backend: oneflow
  - SDXL Base https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes#load-checkpoint---onediff
  - SDXL Quantization https://github.com/siliconflow/onediff/blob/main/README_ENTERPRISE.md#comfyui-sdxl
  - SDXL InstantID
    - InstantID version https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/docs#install-cubiqcomfyui_instantid
    - Example https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/benchmarks/resources/workflows/oneflow/ComfyUI_InstantID
  - SDXL Ipadaptor
    - Ipadaptor version https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/docs#install-cubiqcomfyui_ipadapter_plus
    - Example https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/benchmarks/resources/workflows/oneflow/ComfyUI_IPAdapter_plus
  - SDXL PuLID
    - PuLID version https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/docs#cubiqpulid_comfyui
    - Example https://github.com/siliconflow/onediff/tree/main/onediff_comfy_nodes/benchmarks/resources/workflows/oneflow/PuLID_ComfyUI

## Community
### Performance Report
#### felixsanz
https://www.felixsanz.dev/articles/ultimate-guide-to-optimizing-stable-diffusion-xl
> (onediff) "improves the visual quality of the result, almost halves inference time and the only penalty is a small wait at compilation time. What a great job!" 

#### Omniinfer
https://medium.com/@admin_13769/stable-diffusion-accelerated-up-to-211-2-202b36ac8090
> (onediff) "achieves a relative speedup of 211.2% compared to Xformers on RTX 3090, and a speedup of 205.6% on RTX 4090."

### Performance Report in Chinese
- [OneDiff加速“图生生”，解锁电商AI图像处理新范式 by 图生生](https://mp.weixin.qq.com/s/RvfeNOIbhBbp7vk9O0PaTg)
- [百万用户通话新风潮：仅需50秒，无界AI让彩铃变身短视频 by 无界AI](https://mp.weixin.qq.com/s/c4y8SHKx8KZwcNmkzAC4Aw)
- [Stable Diffusion XL优化终极指南 by Félix Sanz](https://mp.weixin.qq.com/s/IW4ySm9g3-ICDzahWC7uhQ)
- [diffusers SD推理加速方案的调研实践总结 by 行宣](https://mp.weixin.qq.com/s/mie60uytMmHLCvan0nQ87A)

### Feedbacks
- [onediff related tweet on twitter](https://twitter.com/search?q=%22onediff%22&src=typed_query&f=live)
- [onediff related news and feedback on reddit](https://www.reddit.com/search/?q=onediff)

### Online Playground
- [Online Playground](https://github.com/siliconflow/onediff/wiki/OneDiff-Online-Playground)

### Adoptions of OneDiff Community Edition
- <a href="https://github.com/siliconflow/onediff/stargazers"><img src="https://img.shields.io/github/stars/siliconflow/onediff?style=social"></a>
- <a href="https://github.com/siliconflow/onediff/issues?q=is%3Aopen+is%3Aissue"><img src="https://img.shields.io/github/issues/siliconflow/onediff"></a> <a href="https://github.com/siliconflow/onediff/issues?q=is%3Aissue+is%3Aclosed"><img src="https://img.shields.io/github/issues-closed/siliconflow/onediff?color=blue"></a>
- Discord [![](https://dcbadge.vercel.app/api/server/RKJTjZMcPQ?style=square)](https://discord.gg/RKJTjZMcPQ)
- [Adoptions(public repositories which are using onediff)](https://github.com/search?q=%22from+onediff+%22+OR+%22import+onediff+%22+OR+%22+oneflow_compile%22+OR+%22from+onediff.infer_compiler%22+OR+%22OneDiff+integration%22++OR+%22from+onediffx%22+-org%3AOneflow-Inc+-org%3Asiliconflow+NOT+is%3Afork&type=code)
- Community Edition is trusted by the pioneering AIGC Tech organizations/companies to power their production:
  - [NetEase Fuxi Lab(网易伏羲)](https://fuxi.163.com/), and [they are also on Github](https://github.com/NetEase-FuXi)
  - [WuJieAI(无界AI)](https://www.wujieai.com/)



