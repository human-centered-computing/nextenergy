[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextEnergy

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
面向校区建筑与农场的共享能源管理和研究服务，从光伏监测着手。

## 子模块与范围
光伏资产与电表模型，发电、购入、外送、用电和储能状态，能量平衡与产出，预测，异常发电、维护和成本情景。

## 讨论与研究问题
- 能否让逆变器及电表观测与基于位置的 PVGIS 估算、天气和不确定性相互核对？
- 哪些措施能改善自用率和单位有效产出的能耗，又不转移成本或损害可靠性？
- 哪些证据可以区分组件积灰、遮阴、天气和设备故障？

## 边界与职责
负责能源指标和情景。NextIoT 提供遥测与安全指令通道；NextGeo 提供场地背景，NextVision 提供经批准的视觉证据，NextAI 经 API 提供可选模型。不得擅自调度电网、承诺电价、控制电池或发放电气工程认证。

## 拟定的首个里程碑
为一处校园和一处农场建立合成光伏阵列与用电表。只读仪表盘呈现 kW、kWh、每日能量平衡、模拟告警，并明确区分预测和实测。

## 拟定的评估与验收
合成 kWh 平衡的舍入偏差不超过 1%；将缺失电表数据标为缺失而非零；以留出日期比较预测 MAE 与持续性基线；依据经核验的基准计算 kWh/单位与节省量，不依据假定收益。

## 设计依赖（并非运行时集成）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextRole](https://github.com/human-centered-computing/nextrole)

**预期使用方:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextWater](https://github.com/human-centered-computing/nextwater)

## 相关工作与参考资料
- 独立产品仓库: [NextEnergy](https://github.com/human-centered-computing/nextenergy)
- 规范分析: [NENERGY-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextEnergy/ANALYSIS.md)
- 研究讨论: [NextAgora / NextEnergy](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-energy)
- 框架规范: [NextEnergy](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextEnergy)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [SunSpec Modbus](https://sunspec.org/modbus/)
- [SunSpec specifications](https://sunspec.org/specifications/)
- [JRC PVGIS user manual](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-5/pvgis-5-user-manual_en)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。
