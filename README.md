<p align="center">
  <img src="docs/images/banner.png" alt="ai-native-detector">
</p>

# ai-native-detector

**本地专用检测模型框架**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-intro-1f4f82)](https://kwongfei.github.io/ai-native-detector/)

简体中文 | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

把这个仓库交给 AI 编程助手（Cursor、Claude Code 等），说一句「我要检测 X」。AI 按 [`AGENTS.md`](AGENTS.md) 的流程，帮你训出一个本地能用的专用检测模型。

你只做两件事：开头说清楚要检测什么，再给少量样本打标。其余步骤由 AI 自己做，每个环节向你汇报，但不等你批准。

## 特点

- 面向自己的场景训练检测模型，而不是只使用通用预训练模型
- 由 AI 编程助手执行采集、预打标、训练和评测
- 人工只标注少量最有价值的样本
- 用留出的测试集对比微调前后的效果
- 默认在本地完成，图片、视频和权重放在不进入 git 的 `private/`

## 案例

小猫检测是这个流程的一个案例，不是单独的演示程序。

![同一份测试集上，有猫图检出了多少](docs/images/same-testset-detections-no-leak.png)

这张图用的是一份 123 张、经过人工审核的摄像头测试集，其中有猫 78 张，置信度 0.25。没微调的官方模型只检出 6 到 13 张。最早一版针对这个场景微调的 v1 检出 53 张，v2a 检出 55 张，v2b 检出 63 张。继续迭代之后，生产模型检出 75 张。

这份测试集来自私有场景，不随仓库分发。更完整的指标见[技术说明](docs/technical-note.md)。介绍页：[中文](https://kwongfei.github.io/ai-native-detector/) · [English](https://kwongfei.github.io/ai-native-detector/en/)

## 潜在使用场景

- 自己训练任何检测相关的模型
- 结合检测结果做联动，例如宠物跟踪（摄像头可移动）、宠物行为分析（结合视觉语言模型）
- 为通用模型不认识、或在夜间和红外画面里经常漏掉的目标，训练专用检测模型
- 在检测结果上扩展某个区域的进出统计

## 怎么开始

1. 用 AI 编程助手打开本仓库。
2. 告诉它要检测什么，例如「我要检测摄像头里的猫」。
3. 它会先问清楚画面从哪来、机器配置、模型用在哪。你确认产出说明之后，它自己往下做。

## 流程

```mermaid
flowchart LR
  A[开头问清楚] --> B[采集并去重]
  B --> C[本地大模型预打标]
  C --> D[少量人工标注]
  D --> E[训练]
  E --> F[在留出测试集上评测]
  F -->|不达标| B
  F -->|达标| G[交付模型]
```

## 人和 AI 的分工

| 你 | AI |
| --- | --- |
| 开头回答几个问题：检测什么、画面从哪来、机器配置、模型用在哪 | 装环境、采集、预打标、挑样本、建数据集、训练、评测、迭代 |
| 给 AI 挑出来的少量样本打标 | 每个环节汇报打算怎么做、结果如何，然后继续，不等批准 |

## 仓库里有什么

| 路径 | 作用 |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | 给 AI 读的完整流程，这是核心 |
| [`docs/technical-note.md`](docs/technical-note.md) | 为什么要在自己的场景上微调，同一测试集上的迭代，以及大概需要多少数据 |
| [`docs/output_spec.md`](docs/output_spec.md) | 开头问清楚之后写下的产出说明，模板 |
| [`STATUS.md`](STATUS.md) | 进度。换了对话或换了 AI 工具，从这里接着做 |
| [`tools/`](tools/README.md) | 预留：配置检查、去重、数据泄漏检查、评测对比、标注页面，以及一个 YOLO 训练脚本。还没有放进来 |
| `private/` | 你自己的图片、视频和权重，不进 git |

默认交付的是检测模型：目标在不在、在哪里。行为分析、某个区域的进出统计，以及其他检测或分析任务，可以在同一条流程上扩展。

## 参与贡献

欢迎 Issue 和 Pull Request。流程说明、文档、翻译、使用案例，以及 [`tools/`](tools/README.md) 里尚未放入的通用工具，都可以贡献。

提交前请不要加入自己的摄像头画面、地址、密码或其他私人数据。

## 许可证

本仓库的文档与流程说明以 MIT License 发布，见 [LICENSE](LICENSE)。

一旦使用 Ultralytics YOLO 的代码、模型或微调权重，需遵守 AGPL-3.0 或购买官方商业许可。
