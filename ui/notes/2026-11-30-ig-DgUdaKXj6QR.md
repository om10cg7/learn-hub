---
date: 2026-11-29
platform: ig
post_id: DgUdaKXj6QR
author: t.design_creative_designer
url: https://www.instagram.com/reel/DgUdaKXj6QR/
title: 見出しの文字の動かし方5種 — 無料で使える道具つき（DAICHI）
category: ui
---

# 見出しの文字の動かし方5種 — 無料で使える道具つき（DAICHI）

- 日付: 2026-11-29
- 作者: DAICHI｜T.DESIGN @t.design_creative_designer
- 元ネタ: https://www.instagram.com/reel/DgUdaKXj6QR/（約69秒、内容はキャプションで確認）

## 要約

「AI で作ったサイトの見出しは、動かすだけでここまで変わる」— 無料で使える文字の動かし方5つ。背景として、Claude Code にお店のサイトを4回作らせると3回は見出しも他の文と同じくふわっと出るだけ（1回は静止）で、1文字ずつ動く見出しは1回もなかった、という観察がある。

| # | 動き | 道具 | 向いている場面 |
|---|---|---|---|
| 1 | スプリット（1文字ずつ下から順に出る） | GSAP SplitText | 最初の一文に目を引く |
| 2 | スクランブル（英字と数字が入れ替わって決まる） | GSAP ScrambleText | 「新メニュー」のような短い一言 |
| 3 | タイプライター（打って、消して、打ち直す） | Typewriter Effect（TypewriterJS／npm: typewriter-effect） | 1つの見出しで言葉を入れ替える |
| 4 | ウェーブ（文字が波のように揺れる） | anime.js splitText | カフェや整体院のようなやわらかい店 |
| 5 | スクロール連動（1行ずつ色が付く） | SplitText＋ScrollTrigger | 長い説明文でも読んでいる所から目が離れない |

頼み方は「見出しを、SplitTextで1文字ずつ下から出して」と Claude Code に送るだけ。原則は「動かすのは一番読ませたい一文だけ。全部動かすと、どれも目に入らない」。

ライセンスの補足（本人が2026-11-28に公式と GitHub で確認）：GSAP の3つは無料の標準ライセンスで商用可、Typewriter Effect と anime.js は MIT。よく名前の出る Typed.js は2026年1月から GPL-3.0 で商用は有料のため外した、とのこと。

## 学び・所感

- @ale.uiux の Typing animation 6種と同テーマだが、こちらは「AI 生成サイトの見出しが均一になる問題」への処方箋として、道具名とライセンスまで踏み込んでいるのが違い
