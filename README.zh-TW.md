<p align="center">
  <img src="docs/images/banner.png" alt="ai-native-detector">
</p>

# ai-native-detector

**本機專用偵測模型框架**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-intro-1f4f82)](https://kwongfei.github.io/ai-native-detector/)

[简体中文](README.md) | 繁體中文 | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

把這個倉庫交給 AI 程式助手（Cursor、Claude Code 等），說一句「我要偵測 X」。AI 按 [`AGENTS.md`](AGENTS.md) 的流程，幫你訓練一個本機能用的專用偵測模型。

你只做兩件事：開頭說清楚要偵測什麼，再給少量樣本標註。其餘步驟由 AI 自己做，每個環節向你回報，但不等你批准。

## 特點

- 針對自己的場景訓練偵測模型，而不是只使用通用預訓練模型
- 由 AI 程式助手執行蒐集、預先標註、訓練和評測
- 人工只標註少量最有價值的樣本
- 用留出的測試集比較微調前後的效果
- 預設在本機完成，圖片、影片和權重放在不會進入 git 的 `private/`

## 案例

小貓偵測是這個流程的一個案例，不是單獨的示範程式。

![同一份測試集上，有貓圖偵測到了多少](docs/images/same-testset-detections-no-leak.png)

這張圖用的是一份 123 張、經過人工審核的攝影機測試集，其中有貓 78 張，信心分數 0.25。沒微調的官方模型只偵測到 6 到 13 張。最早一版針對這個場景微調的 v1 偵測到 53 張，v2a 偵測到 55 張，v2b 偵測到 63 張。繼續迭代之後，正式使用的模型偵測到 75 張。

這份測試集來自私人場景，不隨倉庫散布。更完整的指標見[技術說明](docs/technical-note.md)。介紹頁：[中文](https://kwongfei.github.io/ai-native-detector/) · [English](https://kwongfei.github.io/ai-native-detector/en/)

## 潛在使用場景

- 自己訓練任何偵測相關的模型
- 結合偵測結果做連動，例如寵物追蹤（攝影機可移動）、寵物行為分析（結合視覺語言模型）
- 為通用模型不認識、或在夜間和紅外線畫面裡經常漏掉的目標，訓練專用偵測模型
- 在偵測結果上擴充某個區域的進出統計

## 怎麼開始

1. 用 AI 程式助手打開本倉庫。
2. 告訴它要偵測什麼，例如「我要偵測攝影機裡的貓」。
3. 它會先問清楚畫面從哪來、機器配置、模型用在哪。你確認產出說明之後，它自己往下做。

## 流程

```mermaid
flowchart LR
  A[開頭問清楚] --> B[蒐集並去重]
  B --> C[本機大模型預先標註]
  C --> D[少量人工標註]
  D --> E[訓練]
  E --> F[在留出測試集上評測]
  F -->|未達標| B
  F -->|達標| G[交付模型]
```

## 人和 AI 的分工

| 你 | AI |
| --- | --- |
| 開頭回答幾個問題：偵測什麼、畫面從哪來、機器配置、模型用在哪 | 安裝環境、蒐集、預先標註、挑選樣本、建立資料集、訓練、評測、迭代 |
| 給 AI 挑出來的少量樣本標註 | 每個環節回報打算怎麼做、結果如何，然後繼續，不等批准 |

## 倉庫裡有什麼

| 路徑 | 作用 |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | 給 AI 讀的完整流程，這是核心 |
| [`docs/technical-note.md`](docs/technical-note.md) | 為什麼要在自己的場景上微調，同一測試集上的迭代，以及大概需要多少資料 |
| [`docs/output_spec.md`](docs/output_spec.md) | 開頭問清楚之後寫下的產出說明，範本 |
| [`STATUS.md`](STATUS.md) | 進度。換了對話或換了 AI 工具，從這裡接著做 |
| [`tools/`](tools/README.md) | 預留：設定檢查、去重、資料洩漏檢查、評測比較、標註頁面，以及一個 YOLO 訓練腳本。還沒有放進來 |
| `private/` | 你自己的圖片、影片和權重，不進 git |

預設交付的是偵測模型：目標在不在、在哪裡。行為分析、某個區域的進出統計，以及其他偵測或分析任務，可以在同一條流程上擴充。

## 參與貢獻

歡迎 Issue 和 Pull Request。流程說明、文件、翻譯、使用案例，以及 [`tools/`](tools/README.md) 裡尚未放入的通用工具，都可以貢獻。

提交前請不要加入自己的攝影機畫面、位址、密碼或其他私人資料。

## 授權

本倉庫的文件與流程說明以 MIT License 發布，見 [LICENSE](LICENSE)。

一旦使用 Ultralytics YOLO 的程式、模型或微調權重，需遵守 AGPL-3.0 或購買官方商業授權。
