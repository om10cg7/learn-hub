---
date: 2026-12-31
platform: threads
post_id: "Dhnn8BQtLSY"
author: "@eliakuratli"
url: "https://www.threads.com/@eliakuratli/post/Dhnn8BQtLSY"
title: "uiarc — 自動化ワークフローを追いやすく見せるノードキャンバスUI"
category: ui
---

# uiarc — 自動化ワークフローを追いやすく見せるノードキャンバスUI

- 日付: 2026-12-31
- 作者: Elia @eliakuratli
- 元ネタ: https://www.threads.com/@eliakuratli/post/Dhnn8BQtLSY
- 紹介先: https://uiarc.dev

## 要約

「Automations should be this easy to follow（自動化はこれくらい追いやすくあるべき）」という一言＋uiarc.dev へのリンク付きの動画投稿。コメント0件・自己返信なし。動画の全編・音声は未確認で、以下はサムネイル1フレームの目視確認に基づく（手順・コードは投稿内にないためコピーボタン対象外）。

画面は白地のノードキャンバスで、「Thank large customers（大口顧客にお礼する）」という自動化1本を、トリガー→条件分岐→アクションの流れとして左から右へ配置している。各ノードはサービス名＋動作（New payment／Write a draft 等）＋中身のプレビュー（変数は色付きチップで表示）を持つカードで、接続線には Yes／No の分岐ラベルが付く。

## 画面の構成（サムネイル目視）

| ノード | 動作 | 中身の例示（画面内表記） |
|---|---|---|
| Stripe | New payment | Customer／Email／Plan: Business／Amount: $1,240.00 |
| Filter | Check two rules | Amount is over $500、Plan is not Free（214 yes／48 no のバー付き） |
| OpenAI（Yes側） | Write a draft | Model 表記と「Thank Customer for choosing Plan…」の下書き |
| Email | Send an email | To／Subject「Thank you, Customer」／Draft ラベル |
| HubSpot | Update the deal | Deal／Value／Lead→Trial→Tasks→Won の進捗バー |
| Slack | Post a message | Channel: #sales、「Customer paid Amount for Plan」 |
| Notion（No側） | Add a row | Table: Small payments／Name: Customer |

- 左上には自動化名＋小さな棒グラフ＋オン／オフのトグル。
- 下部中央にツールバー（追加・各サービスアイコン）と青い「Run」ボタン、右下にズーム表示（100%）。
- 金額・件数・モデル名などはすべて画面内の例示表記で、裏取りなし。

## 既存ノートとの関係

- uiarc（uiarc.dev）は [AIっぽさを止めるUIライブラリ10選（本文は9件）](2026-12-23-x-2135391724923228248.md)（@Ethanm876）に名前とドメインのみ収録済みで、中身の説明はなかった。本投稿はその実物（自動化キャンバスのコンポーネント実演）の初収録のため独立ノート化し、相互参照する。

## 学び・注意点

- 自動化UIの見せ方として、条件分岐の Yes／No と各アクションの中身プレビュー（変数チップ）を1画面で追える構成が参考になる。
- 単一コンポーネント／製品実演の紹介のため、UI用語図鑑の照合対象外。
- 導入前に uiarc.dev 側でライセンス・対応フレームワーク・価格を確認すること（投稿内に情報なし）。
