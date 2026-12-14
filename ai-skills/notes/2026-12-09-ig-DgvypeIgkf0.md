---
date: 2026-12-09
platform: ig
post_id: "DgvypeIgkf0"
author: "@claudecodecafe"
url: "https://www.instagram.com/reel/DgvypeIgkf0/"
title: "AIエージェント向け Cloudflare 新CLI「cf」1.0 正式公開（Claude Code Cafe）"
category: ai-skills
---

# AIエージェント向け Cloudflare 新CLI「cf」1.0 正式公開（Claude Code Cafe）

- 投稿者: ☕ Claude Code Cafe（@claudecodecafe、2026-12-09）
- 投稿: https://www.instagram.com/reel/DgvypeIgkf0/
- 公式リポジトリ: https://github.com/cloudflare/cf

## 要約

Cloudflare のサービス全体を1つの CLI で扱える新ツール「cf」が、AIエージェント向けをうたって 1.0 として正式公開されたという紹介動画（約57秒）。

## ポイント

- **コマンド数は2,900以上**（動画内表記）。API から生成されており、実行結果は JSON で返るため、エージェントが機械的に読み取りやすい。
- **やりたいことからコマンドを探せる**: 自然な言葉で検索すると合うコマンドが見つかる。動画では「DNSレコードを作る」→ `cf dns records create` の例が示されている。
- **エージェントの作業フロー**: `cf cli search` でコマンドを探す → `cf schema` で引数を確認する → `--dry-run` で送信前に確かめる → 結果を JSON で受け取る、という流れ。
- **Wrangler からの移行**: `cf migrate` で既存の Wrangler 設定を `cloudflare.config.ts` に移せる（動画では `cf migrate --dry-run` で TypeScript 設定ファイルが更新される様子）。
- **テレメトリ注意**: 使い方の匿名データは既定で送られる。止める場合は `cf cli telemetry disable`。

## メモ

- 数値（2,900以上のコマンド等）は動画・キャプション内表記で、公式ドキュメントでの裏取りはしていない。
- 動画制作には VOICEVOX（冥鳴ひまり）と自作ツール vshot（github.com/ClaudeCodeCafe/vshot）が使われている旨がキャプションにある。
