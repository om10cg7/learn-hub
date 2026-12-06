---
date: 2026-12-03
platform: ig
post_id: DggQvRlgjdL
author: claudecodecafe
url: https://www.instagram.com/reel/DggQvRlgjdL/
title: /claude-api に harness-audit 追加 — 古いモデル向けハーネスの直し案（Claude Code Cafe）
category: ai-skills
---

# /claude-api に harness-audit 追加 — 古いモデル向けハーネスの直し案（Claude Code Cafe）

- 日付: 2026-12-03
- 作者: ☕ Claude Code Cafe @claudecodecafe
- 元ネタ: https://www.instagram.com/reel/DggQvRlgjdL/（約48秒、内容はキャプションで確認。リリースへのリンクつき）

## 要約

Claude Code の /claude-api スキルに **harness-audit** が追加された。古いモデル向けに組んだハーネスの直し案を出す機能で、見る観点は、ループの上限、サブエージェント、コンテキストの管理、差し込むリマインダー、セッション開始時のコード。直し案は diff で提案される。プロンプト全体の見直しは prompt-audit が担当。

出典として Claude Code v2.1.335 のリリースが示されている：https://github.com/anthropics/claude-code/releases/tag/v2.1.335

## 学び・所感

- ハーネス（足場）側の監査をスキルとして切り出したのが新しい。モデルが新しくなると古い足場が足を引っ張る、という前提での「直し案 diff」形式
