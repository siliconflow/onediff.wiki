## 多尺寸输入遇到的两个子问题
stable diffuison 任务在实际部署时，需要支持多 shape 的推理，当前采用了每种 shape 一个 graph 的方式来实现。一个实际用户那边需要9种输入，对应9个 graph。多个 graph 使用遇到两个问题。

问题1，常量折叠新产生的 tensor，多个 graph 间没有共享，导致多余开销。input 不同但是其它相同的每个 graph，编译都会做常量折叠，常量折叠会把和 input 无关的常量编译时计算好，这样运行时就无需计算。带来的问题是会产生新 tensor，而每个 graph 都产生自己新 tensor的话，多个 graph 之间就冗余了。

问题2, 多个 graph，上线服务时启动编译，时间比较久。用户反馈线上机器 cpu 比较弱，编译慢，希望离线编译好，线上直接加载使用。因为采用预测接口触发编译，stable diffuison unet 编译9个图（每个6.5s，共58.5s）和执行9个输入的推理，总时间约150s（在oneflow 15机器做的测评）。

## 当前新增的解决办法
对于问题1，多个 graph 共享 pass 优化后的图和常量折叠后的参数。对于stable diffuison  的 9 种 input，打开共享，可以节约近一半显存开销，每个图可以节约28%的编译时间。

对于问题2，支持离线编译，把 graph 编译后的执行计划等运行时状态保存下来，编译一次后所有线上服务加载编译结果就可使用。采用 graph 加载，stable diffuison unet 加载9个图，每个不到1s，共约8s，而之前需要150s。

以上办法**适用于在线推理的输入shape 是有限的几种的场景**，可以明显的减少显存和编译时间。适合优化那种限定几种尺寸的在线服务。

## 使用说明
这里是一个测试用例，可以先跑通来验证功能：https://github.com/Oneflow-Inc/diffusers/blob/oneflow-fork/tests/test_pipelines_oneflow_graph_load.py

使用依赖更新下几个版本：
### Update oneflow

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

### Update transformers
Delete the local folder which contains the oneflow fork of transformers, directly use the official transformers

```
python3 -m pip install transformers>=4.26
```
### Update diffusers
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