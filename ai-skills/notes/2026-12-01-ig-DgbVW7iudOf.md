---
date: 2026-12-01
platform: ig
post_id: "DgbVW7iudOf"
author: "@igao.ia"
url: "https://www.instagram.com/reel/DgbVW7iudOf/"
title: "Harness² — 使うほど賢くなる自己学習エージェント（Igor Henrique）"
category: ai-skills
---

# Harness² — 使うほど賢くなる自己学習エージェント（Igor Henrique）

- 日付: 2026-12-01
- 作者: Igor Henrique @igao.ia（ポルトガル語のリール、約47秒）
- 元ネタ: https://www.instagram.com/reel/DgbVW7iudOf/

## 要約

Google Research の無料ツール「Harness²（Harness 2）」で、使うたびに自分で学んで賢くなる AI エージェントを作れる、という紹介。タスクを渡すだけで、指示・メモリ・ツール・skills の設定を変えた複数バージョンを試し、結果を比べて良かったものだけを残し、教訓を次回用に保存する。ガイドは「GOOGLE」とコメントすると DM 配布の形式で、投稿内に手順本文はない。

キャプションの7点:

1. 自分で学ぶ: タスクごとにエージェントが改善する
2. バージョンを試す: 同じタスクを設定違いで実行する
3. 結果を比べる: 良かったものだけ残す
4. 教訓を保存する: 次のタスクは最初から賢く始まる
5. エージェントの部品をいじる: 指示・メモリ・ツール・skills
6. Claude Code と Codex から直接動かせる（投稿内表記。公式との差異は下記）
7. 無料: Google Research の GitHub でオープンソース

動画内のデモ例は台帳（ledger）の集計タスクで、`harness2-demo --k 2` の実行画面と、教訓が 2→4→7→9 件と積み上がる様子が映る。

## 裏取りメモ

- 実在確認済み: 公式リポジトリ [google-research/harness2](https://github.com/google-research/harness2)（Apache-2.0、2026-10-06 作成）と論文「Harness²: Recursive Agent Harnessing for an Open World」（arXiv:2610.14224、Northwestern University＋Google Cloud AI Research）。
- 仕組みの正式名は recursive agent harnessing。モデル本体は固定したまま、周りのハーネス（プロンプト・ツール・メモリ・skills・オーケストレーション等）を最適化する。2段の再帰: ①タスク単位で Propose–Probe–Compose（編集案を提案→同じタスクで試す→対比で良かった編集を合成。正解ラベルなしで判定）②その過程から得た教訓で「継続的改善ハーネス」を更新し、将来のタスクに活かす。
- 編集できる部品は公式では8つ: system prompt／guardrails／memory／tool guidance／subagents／skills／scripts／plugins。
- 動画の「Claude Code 対応」は公式 README と食い違う: 公式の実行系は OpenCode と Codex。Claude Code 対応は投稿内表記で未確認。
- スター数は表記が割れている（キャプション「2.3万超」／動画内「2.5万超」／画面のスクショ「23.6k」）ため、いずれも動画内表記として扱い、現在値は未確認。
- 公式ベンチマーク（README 表記）: 1ステップで WorkBuddy-Bench 最大+11.5点、JobBench +4.5点、LAB +11.8ポイント（GLM-5／Gemini 3.5 Flash）。導入は Linux＋Python 3.12＋uv。公式 Google 製品ではなく、サポート対象外の研究プロジェクトと明記されている。

## 関連ノート

- [Google Artemis（Android操作OSS、同作者）](2026-10-26-DemTZvqNMOB.md)
- [AIエージェントの費用を抑える仕組み12選（Swarm）](2026-12-14-x-2132436902603280777.md)
- [Claudeに毎日1本動画を投稿させる自動化マシン（同作者）](2026-12-12-ig-Dg2dWAuNS-H.md)
