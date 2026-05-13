# FAQ

## Q1：我运行 `yolo train model=Module/11/YOLO11-LAE-backbone.yaml ...` 报“找不到 LAE”怎么办？

这是因为 Ultralytics 的模型解析器默认只认识它自身内置的模块名。你需要把 [LAE.py](file:///workspace/Module/AddModules/LAE.py) 的 `LAE` 注入/注册到解析器可见范围，并保证 YAML 里的模块名能映射到对应类。详见：[05-与 Ultralytics 的集成](file:///workspace/codewiki/05-%E4%B8%8E%20Ultralytics%20%E7%9A%84%E9%9B%86%E6%88%90.md)。

## Q2：我启用 FreqFusion 后报 `mmcv.ops` 或 `carafe` 相关错误？

`FreqFusion` 依赖 `mmcv.ops.carafe`（见 [FreqFusion.py](file:///workspace/Module/AddModules/FreqFusion.py#L3-L7)）。你需要安装与本机 PyTorch/CUDA 版本匹配、并且包含 ops 的 mmcv 构建。

建议先用不含 `FreqFusion` 的 YAML 跑通，再处理 mmcv。

## Q3：数据集只有 zip，没有 `data.yaml`，怎么训练？

Ultralytics 训练需要一个数据集配置文件 `data.yaml`，你需要解压 zip 并按你的目录结构编写配置。可参考：[02-快速开始](file:///workspace/codewiki/02-%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B.md) 中的模板。

## Q4：train.py/predict.py/val.py 是否必须用？

不一定。这三个文件是对 Ultralytics detect 任务的适配器实现（分别继承 BaseTrainer/BasePredictor/BaseValidator），用于你需要在训练/推理/评估链路上做深度自定义时参考或替换。

