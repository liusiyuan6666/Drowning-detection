# 与 Ultralytics 的集成

本仓库的训练/推理/验证流程依赖 `ultralytics`，同时模型 YAML 引用了自定义模块（`AddModules/`）。要让 `yolo train model=...yaml` 能解析这些模块名，需要把自定义模块“暴露”给 Ultralytics 的模型解析过程。

## 你会遇到的典型报错

- `KeyError: 'LAE'` / `ModuleNotFoundError` / `AttributeError`：模型解析时找不到 YAML 中引用的模块名
- `ModuleNotFoundError: mmcv.ops...` 或 `carafe` 相关错误：FreqFusion 依赖的 mmcv ops 未正确安装

## 模块名映射问题（必须处理）

仓库内存在 YAML 模块名与代码导出类名不一致的情况，例如：

- YAML：`C3k2_GhostModule`（见 [YOLO11-C3k2-GhostModule.yaml](file:///workspace/Module/11/YOLO11-C3k2-GhostModule.yaml#L14-L27)）
- 代码：导出 `GhostC3k2`（见 [DynamicConvModule.py](file:///workspace/Module/AddModules/DynamicConvModule.py#L15-L16)）

这意味着你至少需要做一层别名映射（让解析器能用 `C3k2_GhostModule` 找到对应的 Python 类）。

## 推荐集成方式（工程化）

把本仓库作为一个可安装的 Python 包，并在包加载时完成以下两件事：

1. 导入所有自定义模块（让类定义进入可见命名空间）
2. 将 YAML 中用到的模块名注册/映射到对应的类

优点：不需要修改 `site-packages/ultralytics`；迁移/复现更稳定。

## 临时集成方式（不推荐，但最省事）

直接在你本地 Python 环境的 `ultralytics` 安装目录里：

1. 把 `AddModules/*.py` 的类实现合并/拷贝到 Ultralytics 的某个模块文件中
2. 在解析 YAML 的位置增加别名，例如把 `C3k2_GhostModule` 指向 `GhostC3k2`

缺点：升级 Ultralytics 或重装环境后需要重复操作；也不利于团队协作。

## 环境兼容性提示（FreqFusion/mmcv）

`FreqFusion` 使用 `mmcv.ops.carafe`（见 [FreqFusion.py](file:///workspace/Module/AddModules/FreqFusion.py#L3-L7)），该依赖通常与 PyTorch/CUDA 版本强绑定。

排错顺序建议：

1. 先不启用 `FreqFusion`，用不依赖 mmcv 的 YAML（如基线/LAE/iSCSA）跑通训练
2. 再单独安装符合版本的 `mmcv`（带 ops）
3. 最后启用含 `FreqFusion` 的 YAML

