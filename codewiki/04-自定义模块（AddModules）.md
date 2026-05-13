# 自定义模块（AddModules）

自定义模块位于 [Module/AddModules](file:///workspace/Module/AddModules)，用于在 YOLO11 的 backbone/head 中替换或插入新的算子模块。

## LAE：轻量自适应下采样

- 文件：[LAE.py](file:///workspace/Module/AddModules/LAE.py)
- 导出：`LAE`（见 `__all__`）
- 作用：用注意力权重对 2×2 区域的下采样特征进行自适应融合，替代固定 stride=2 的卷积下采样。

## iSCSA / C2PSAiSCSA：空间-通道分离注意力

- 文件：[iSCSA.py](file:///workspace/Module/AddModules/iSCSA.py)
- 导出：`iSCSA`, `C2PSAiSCSA`（见 `__all__`）
- 作用：在空间维（H/W）与通道维分别建模注意力；在 YAML 中主要用于替换 `C2PSA`。

## FreqFusion：频域感知特征融合

- 文件：[FreqFusion.py](file:///workspace/Module/AddModules/FreqFusion.py)
- 导出：`FreqFusion`（见 `__all__`）
- 关键依赖：`mmcv.ops.carafe`（见 import）
- 作用：在高/低分辨率特征之间做频域增强与融合；常用于重构 head 的特征融合路径。

## Bi_FPN：带可学习权重的多路融合

- 文件：[BiFPN.py](file:///workspace/Module/AddModules/BiFPN.py)
- 类名：`Bi_FPN`
- 作用：对输入特征列表做加权求和融合（权重可学习并归一化）。

## GhostC3k2（DynamicConv + Ghost）：轻量化堆叠块

- 文件：[DynamicConvModule.py](file:///workspace/Module/AddModules/DynamicConvModule.py)
- 导出：`GhostC3k2`（见 `__all__`）
- 思路：
  - DynamicConv：CondConv2d 多专家条件卷积（路由权重由输入生成）
  - GhostModule：用 cheap ops 补充特征以降低计算量

## 注意：模块名与 YAML 的一致性

YAML 中使用的模块名需要能被 Ultralytics 的模型解析器识别。当前仓库存在“YAML 名称”和“Python 类名”可能不一致的情况，例如：

- YAML：`C3k2_GhostModule`（见 [YOLO11-C3k2-GhostModule.yaml](file:///workspace/Module/11/YOLO11-C3k2-GhostModule.yaml)）
- 代码导出：`GhostC3k2`（见 [DynamicConvModule.py](file:///workspace/Module/AddModules/DynamicConvModule.py#L15-L16)）

如何处理这一类映射见： [05-与 Ultralytics 的集成](file:///workspace/codewiki/05-%E4%B8%8E%20Ultralytics%20%E7%9A%84%E9%9B%86%E6%88%90.md)

