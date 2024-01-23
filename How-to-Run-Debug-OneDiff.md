## How to Run
https://github.com/siliconflow/onediff?tab=readme-ov-file#install-from-source-or-using-in-docker


## How to Debug
#### Enable ONEDIFF_DEBUG
```
export ONEDIFF_DEBUG=1
```
This will enable the debug info of:
- code transform process of oneflow_compile;
- graph build process of nn.Graph in oneflow_compile;

#### Enable ONEFLOW_DEBUG_MODE
```
export ONEFLOW_DEBUG_MODE=1
```
This will enable the debug info of:
- detailed graph build process of nn.Graph in oneflow_compile;