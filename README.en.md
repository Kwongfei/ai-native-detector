<p align="center">
  <img src="docs/images/banner.png" alt="ai-native-detector">
</p>

# ai-native-detector

**A local framework for custom object-detection models**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-intro-1f4f82)](https://kwongfei.github.io/ai-native-detector/en/)

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | English | [日本語](README.ja.md) | [한국어](README.ko.md)

Hand this repository to an AI coding assistant (Cursor, Claude Code, and similar) and say "I want to detect X". The assistant follows [`AGENTS.md`](AGENTS.md) and trains a custom detection model you can run locally.

You do two things: say what you want to detect, and label a small number of samples. The assistant does the rest. It reports at each stage, and does not wait for your approval.

## Features

- Train a detector for your own scene, instead of relying only on a general pretrained model
- An AI coding assistant handles collection, pre-labeling, training, and evaluation
- You label only a small set of the most useful samples
- A held-out test set is used to compare the model before and after fine-tuning
- The work stays local by default. Images, videos, and weights go in `private/`, which is not committed

## Case study

Cat detection is one case study of this workflow, not a separate demo program.

![How many cat frames were detected on the same test set](docs/images/chart-en.png)

The chart uses a 123-image camera test set reviewed by a person. 78 of those images contain a cat. The confidence threshold is 0.25. Stock models detected 6 to 13 of the cat images. The first version fine-tuned for this scene, v1, detected 53. Later versions detected 55 (v2a) and 63 (v2b). After further iteration, the production model detected 75.

The test set comes from a private scene and is not distributed with this repository. More detail is in the [technical note](docs/technical-note.md), which is in Chinese. Intro page: [English](https://kwongfei.github.io/ai-native-detector/en/) · [中文](https://kwongfei.github.io/ai-native-detector/)

## Potential use cases

- Train any detection-related model yourself
- Use detection results to drive the next action, for example pet tracking with a camera that can move, or pet behavior analysis combined with a vision-language model
- Train a detector for objects a general model does not know, or often misses at night or in infrared footage
- Extend detection results into entry and exit counts for a specific area

## Getting started

1. Open this repository with an AI coding assistant.
2. Tell it what to detect, for example "I want to detect cats in the camera".
3. It asks where the footage comes from, what machine you have, and where the model will run. After you confirm the output spec, it continues on its own.

## Workflow

```mermaid
flowchart LR
  A[Clarify the goal] --> B[Collect and dedupe]
  B --> C[Pre-label with a local model]
  C --> D[Label a few samples]
  D --> E[Train]
  E --> F[Evaluate on a held-out set]
  F -->|Not good enough| B
  F -->|Good enough| G[Deliver the model]
```

## Who does what

| You | The AI |
| --- | --- |
| Answer a few questions at the start: what to detect, where the footage comes from, the machine, and where the model will run | Set up the environment, collect data, pre-label, choose samples, build the dataset, train, evaluate, and iterate |
| Label the small set of samples the AI picks | Report what it plans to do and what happened at each stage, then continue without waiting for approval |

## What's in the repository

| Path | Role |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | The full workflow for the AI. This is the core. Currently in Chinese |
| [`docs/technical-note.md`](docs/technical-note.md) | Why fine-tune on your own scene, the iterations on one test set, and roughly how much data is needed. Currently in Chinese |
| [`docs/output_spec.md`](docs/output_spec.md) | Template for the output spec written after the opening questions. Currently in Chinese |
| [`STATUS.md`](STATUS.md) | Progress. If the conversation or the AI tool changes, continue from here. Currently in Chinese |
| [`tools/`](tools/README.md) | Reserved for config checks, deduplication, leakage checks, evaluation comparison, a labeling page, and a YOLO training script. Not added yet |
| `private/` | Your own images, videos, and weights. Not committed |

The default deliverable is a detection model: whether the object is there, and where it is. Behavior analysis, entry and exit counts for an area, and other detection or analysis tasks can be added on the same workflow.

## Contributing

Issues and pull requests are welcome. Contributions can be workflow notes, documentation, translations, use cases, or the shared tools that are not yet in [`tools/`](tools/README.md).

Please do not include your own camera footage, addresses, passwords, or other private data.

## License

The documentation and workflow notes in this repository are released under the MIT License. See [LICENSE](LICENSE).

If you use Ultralytics YOLO code, models, or fine-tuned weights, you must follow AGPL-3.0 or buy the official commercial license.
