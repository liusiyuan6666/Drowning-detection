# 模型配置（YAML）

所有模型结构 YAML 位于 [Module/11](file:///workspace/Module/11)。

## 基线：yolo11.yaml

- [yolo11.yaml](file:///workspace/Module/11/yolo11.yaml)
- backbone/head 的标准 YOLO11n 配置，Detect 使用 P3/P4/P5 三个尺度输出。

## 变体一：LAE 下采样 backbone

- [YOLO11-LAE-backbone.yaml](file:///workspace/Module/11/YOLO11-LAE-backbone.yaml)
- 思路：把 backbone 中的下采样 Conv 替换为 `LAE`（轻量自适应下采样）
  - 例如第 1、3、5、7 层下采样处使用 `LAE`（见 YAML 中的 `module: LAE`）

## 变体二：Ghost + DynamicConv 的 C3k2 结构

- [YOLO11-C3k2-GhostModule.yaml](file:///workspace/Module/11/YOLO11-C3k2-GhostModule.yaml)
- 思路：把主干和头部的 `C3k2` 替换为 `C3k2_GhostModule`
  - 该模块实现位于 [DynamicConvModule.py](file:///workspace/Module/AddModules/DynamicConvModule.py)

## 变体三：iSCSA 注意力替换 C2PSA

- [YOLO11-C2PSA-iSCSA.yaml](file:///workspace/Module/11/YOLO11-C2PSA-iSCSA.yaml)
- 思路：把基线的 `C2PSA` 换成 `C2PSAiSCSA`
  - 该模块实现位于 [iSCSA.py](file:///workspace/Module/AddModules/iSCSA.py)

## 变体四：FreqFusion + BiFPN 重构 head

- [YOLO11-FreqFusion-BiFPN.yaml](file:///workspace/Module/11/YOLO11-FreqFusion-BiFPN.yaml)
- 思路：
  - 先把 P3/P4/P5 三路特征统一压到 256 通道
  - 使用 `FreqFusion` 做跨尺度的频域感知特征融合
  - 使用 `Bi_FPN` 做带可学习权重的多路融合

## 组合变体（多模块叠加）

- [YOLO11-LAE-backbone-C3k2-GhostModule-backbone-C2PSA-iSCSA-FreqFusion-BiFPN.yaml](file:///workspace/Module/11/YOLO11-LAE-backbone-C3k2-GhostModule-backbone-C2PSA-iSCSA-FreqFusion-BiFPN.yaml)
- 在同一套结构中叠加：
  - backbone 下采样：LAE
  - 主干/头部堆叠块：C3k2_GhostModule
  - 注意力：C2PSAiSCSA
  - head：FreqFusion + Bi_FPN

## 使用建议

- 先从单一改动的变体跑通（例如仅 LAE 或仅 iSCSA），再尝试组合变体。
- 组合变体的依赖更复杂，特别是 `FreqFusion` 依赖 `mmcv.ops.carafe`，更容易出现环境兼容问题。

