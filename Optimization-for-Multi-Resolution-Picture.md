This topic introduces two problems encountered by multi-shape input (Multi-Resolution Picture) and corresponding solutions, and provides detailed usage instructions.

## Two problems and corresponding solutions
When a stable diffusion task is actually deployed, it needs to support multi-shape inference. Currently, one graph for each shape is used to implement it. For example, a user may require 9 types of inputs, each corresponding to a different graph. There are two problems with using multiple graphs and the corresponding optimizations are listed below.

### Optimization 1: Lower CUDA memory
**Problem**: Constant folding of the newly generated tensor and no sharing between multiple graphs result in redundant overhead. 

**Solution**: Multiple graphs with different input shapes but the same parameters share the pass-optimized graph and constant folded parameters. 

### Optimization 2: Reduce online compilation time
**Problem**: Multiple-graph compilation that started when the online service is launched takes a long time.

**Solution**: Support offline compilation and save runtime state like the execution plan after graph compilation. After compiling once, all online services can load the compilation results and use them. 

## Usage Instructions

- Install the latest version of Oneflow diffusers by following the instructions in the readme: https://github.com/Oneflow-Inc/diffusers

- Run the test script:
```
python3 diffusers/examples/text_to_image_graph_load.py
```

### Optimization 1: Lower CUDA memory

- Turn on `pipe.enable_graph_share_mem()` to enable memory sharing between multiple graphs with different input shapes but the same parameters. This will allow the graphs to share:
    - Compiled pass optimization results;
    - Constant folded parameters.

> **Note**: To improve memory-sharing effects and further reduce memory usage, sort the input shapes from large to small before triggering graph compilation.

### Optimization 2: Reduce online compilation time

- To compile and save the graph:
    1. Turn on `pipe.enable_save_graph()` to enable graph saving;
    2. Call the pipe to generate images, which will trigger compilation and cache the compilation results.
    3. Call `pipe.save_graph(graph_save_path)` to save the graph. The cached compilation results will be saved at this time.

> **Note**: Make sure the `graph_save_path` folder exists before saving the graph. The graph cache will be stored under `graph_save_path`.

- To load the graph and use it:
    - Execute `pipe.load_graph(graph_save_path, compile_unet=True, compile_vae=True)`.

The previously saved cache will be restored, loading the saved graph into the pipe's graph cache. When the pipe is called for inference later, it will utilize the graph cache to avoid compilation.

> **Note**: You can verify this feature by running through the example provided: https://github.com/Oneflow-Inc/diffusers/blob/main/examples/text_to_image_graph_load.py.

## Optimization Significance
For the first problem, the compilation of each graph whose input is different but otherwise the same will perform constant folding, which will calculate the constants that have nothing to do with the input at compile time. Therefore, it is unnecessary to calculate them repeatedly at runtime. The problem is that a new tensor will be generated, and each graph generating its own new tensor will lead to redundancy between multiple graphs. For the 9 kinds of inputs of stable diffusion, enabling sharing can save nearly half of the CUDA memory overhead, and save 28% of the compilation time for each graph.

For the second problem, users reported that the online machine CPU is relatively weak, and the compilation is slow. They hope that the offline compilation can be done well, and the compiled graphs can be directly loaded and used online. Because the compilation is triggered by the predictive interface, stable diffusion UNet compiles 9 graphs (6.5s each, 58.5s in total) and executes 9 input inferences, with a total time of about 150s (tested on Oneflow 15 machine). Through optimization, when using graph loading, stable diffusion UNet can load 9 graphs, each less than 1s, a total of about 8s, while it took 150s before.

The above methods **applicable to scenarios with limited input shape options for online inference** can significantly reduce GPU memory and compilation time. Suitable for optimizing online services that are limited to a few input sizes.

## Related issues
- https://github.com/Oneflow-Inc/diffusers/pull/83#issuecomment-1413122072
- https://github.com/Oneflow-Inc/diffusers/issues/75
- https://github.com/Oneflow-Inc/diffusers/issues/98
