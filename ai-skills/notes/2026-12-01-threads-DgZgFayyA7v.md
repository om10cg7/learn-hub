---
date: 2026-12-01
platform: threads
post_id: "DgZgFayyA7v"
author: "@mengto"
url: "https://www.threads.com/@mengto/post/DgZgFayyA7v"
title: "村づくりゲームをコードで3日制作、使ったスキル3種を配布（Meng To）"
category: ai-skills
---

# 村づくりゲームをコードで3日制作、使ったスキル3種を配布（Meng To）

- 日付: 2026-12-01
- 作者: Meng To @mengto
- 元ネタ: https://www.threads.com/@mengto/post/DgZgFayyA7v
- 媒体: 動画

## 要約

狩り・農作業・資源管理・城づくりができる「cozy village builder」を、コードだけで3日で作ったという制作報告（「3日」は投稿内表記・裏取りなし）。ゲームエンジンは使わず Three.js をスクラッチで構築（作者の返信より）。現在はまだデモ段階とのこと。制作に使った自作スキル3種が GitHub リリースで zip 配布されているのが要点。

## 使用ツール・構成

| 要素 | 担当 |
|---|---|
| 実装基盤 | Astra 6.2（コード生成まわり） |
| ゲームエンジン | Three.js をスクラッチ実装（エンジン不使用） |
| キャラクター（3D） | Tripo 3D |
| 音楽 | ElevenLabs |
| 効果音 | Earshot スキル |

## 配布されているスキル（GitHub: MengTo/Skills のリリース）

| スキル | ファイル | 用途（名前からの読み） |
|---|---|---|
| 3D Structures | structures.zip | 3D の建物・構造物生成 |
| Glass UI | glass-ui.zip | ガラス質感の UI |
| Build Animation | build-animation.zip | 建築時のアニメーション |

- 配布元: https://github.com/MengTo/Skills/releases/download/bw/structures.zip ほか（リリースタグ bw）

## 作者の返信から

- 「どこで遊べる？」→ まだデモ段階
- 「エンジンもコードで作ったのか？」→ 全部 Three.js のスクラッチで、現時点でゲームエンジンは使っていない

## 学び・所感

- ゲーム制作でも「スキル」を部品として切り分け、構造物／UI／アニメーションのように責務ごとに配布する形が定着しつつある。
- 3D アセット（Tripo）、音楽（ElevenLabs）、効果音（Earshot スキル）と、生成系ツールを工程ごとに割り当てる構成が参考になる。
