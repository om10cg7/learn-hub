---
date: 2026-10-14
platform: threads
post_id: DegOyxTH7wt
author: "Quang Huy @huylamai"
url: "https://www.threads.com/@huylamai/post/DegOyxTH7wt"
title: "強いモデル≠良いエージェント — Agent HarnessがAIの働き方を決める（Quang Huy）"
category: ai-skills
---

# 強いモデル≠良いエージェント — Agent HarnessがAIの働き方を決める

キャプションは「Harness Engineer」の一言。ベトナム語の図解カルーセル「SERIES 6 SLIDE / AGENT SYSTEMS」の1枚目で、強いモデルと良いエージェントは別物であり、AIの働き方を決めるのはAgent Harness（システム）だと主張する。

## 図解の構成（1枚目）

LLM Model（指示を受け、推論し、応答を生成する）は全体の一部にすぎず、その周囲のAgent Harnessが調整し、能力を拡張し、実世界でのAIの働き方を決める。

| 構成要素 | 役割 | 例 |
|---|---|---|
| Runtime | タスクを調整し、エージェントのライフサイクルを管理 | Scheduler／Planner／Executor |
| Tools | ツールを接続し、行動能力を拡張 | Web Search／APIs／Code Interpreter／Database |
| State | 文脈・記憶・作業状態を保存 | Memory／Session／Knowledge Base |
| Environment | 実世界と相互作用し、環境からフィードバックを受ける | Web／OS／Apps／External Systems |
| Verification | 評価・確認し、結果の信頼性を確保 | Self-check／Refinement／Human-in-the-loop／Evaluation |

締めは、強いモデルは推論を良くするが、AIが何を・どのように・どこまで信頼できる形でできるかを決めるのはAgent Harnessだという主張。

## 未確認範囲

カルーセルは全6枚のシリーズと表示されているが、目視確認できたのは1枚目のみ。2〜6枚目の内容は未確認で、コピーボタン対象外。

## 関連

- [AIエージェントの4層エンジニアリング（Prompt／Context／Harness／Loop）](2026-11-22-2124453031559491672.md)
- [The Harness Is the Machine — プロンプトエンジニアリングは死んだ（damkin）](2025-10-29-x-2115794667706957858.md)
