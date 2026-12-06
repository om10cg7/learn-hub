---
date: 2026-12-05
platform: youtube
post_id: "n1XiEjgO3LE"
author: "@gear_aidev"
url: "https://youtube.com/shorts/n1XiEjgO3LE"
title: "Claude Code の許可確認を減らす /fewer-permission-prompts"
category: ai-skills
---

# Claude Code の許可確認を減らす /fewer-permission-prompts

- チャンネル: ギア AI開発の小ワザ（@gear_aidev）
- 投稿日: 2026-12-05（ページ表示は「3時間前」の相対表示のみ。取得日 2026-12-05 として記録）
- 元タイトル: 許可の確認228回、自分で決めるべきだったのは…？
- 出典: Zenn の記事（ryoushi_s さん・1人の実測）と Claude Code 公式ドキュメント（動画概要欄に 2026-12-02 確認と明記）
- チャンネルは個人運営の非公式チャンネル。音声は合成（VOICEVOX：冥鳴ひまり）

## 概要

Claude Code の許可確認の大半は「ルールで決められる」もので、自分で判断が必要なのはごく一部。ターミナルで `/fewer-permission-prompts` を1回実行すると、よく出る読み取り専用操作が許可リストに入り、次から確認されなくなる、という小ワザ。

## 実測データ（1人の実測・Zenn 記事より）

- 1人が6日あまり（162.4時間）使った間の許可確認は **228回**
  - 内訳: 許可 213・拒否 6・無回答で閉じた 9
- 分類すると:
  - ルールで決められた: **211回**
  - 自分で決める必要があった: **13回**（分類できた224回のうち 5.8%、約17回に1回）
  - その他（コマンドの中身を見ないと分けられない）: 4回
- 回答までの時間の中央値は30秒。AIが回答を待った時間は合計 **712.2分（約12時間）**

※ 数字は1人・1台の実測であり、他の使い方に当てはまるかは不明（動画内でも明言されている）。

## 対策: /fewer-permission-prompts

1. いつもアプリで開いているのと同じフォルダでターミナルを開く
2. `claude` と打って Claude Code を起動する
3. `/fewer-permission-prompts` を実行する

- 過去の会話記録から、よく出る「中身を変えない操作」（読むだけの Bash と MCP）の確認を拾い、そのプロジェクトの `.claude/settings.json` の許可リストに追加する。追加されたものは次から聞かれない
- デスクトップアプリの入力欄の「/」一覧には出ないコマンドなので、ターミナルで1回打つ必要がある（2026-12-02 に確認済みと概要欄に明記）
- 効くのは打ったフォルダ（プロジェクト）のみ。他のフォルダでは、そのフォルダでもう1回打つ
- アプリのローカルセッションも同じ settings.json を読むため、追加した許可はアプリでも効く
- 追加されるのは中身を変えない操作だけ。送信・削除などは、別に許可していなければ従来どおり確認される
- `/permissions` もアプリでは使えない。アプリでは設定ファイルを直接書くか、ターミナルで打つ

## 出典（概要欄より）

- Zenn「許可の確認 228 枚を数えて、聞く場面を絞った」（ryoushi_s さん・1人の実測） https://zenn.dev/ryoushi_s/articles/45562d7345caaa
- Claude Code 公式ドキュメント（Commands） https://code.claude.com/docs/en/commands
- Claude Code 公式ドキュメント（Desktop） https://code.claude.com/docs/en/desktop
