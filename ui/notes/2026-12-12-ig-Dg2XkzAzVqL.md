---
date: 2026-12-12
platform: ig
post_id: Dg2XkzAzVqL
author: "@code.xr"
url: "https://www.instagram.com/reel/Dg2XkzAzVqL/"
title: "Sidebar V11 — バーガンディテーマのサイドバー（Arastoo）"
category: ui
---

# Sidebar V11 — バーガンディテーマのサイドバー（Arastoo）

- 出典：Instagram @code.xr（Arastoo）のリール「Sidebar V11」（2026-12-12投稿）
  - https://www.instagram.com/reel/Dg2XkzAzVqL/
  - 内容は動画解析で確認。実装は React.js / CSS3 / HTML5、ソースコードは「Code」コメントで配布の形式（投稿内にコード本文はなく、コピーボタン対象外）
- 関連：notes/2026-11-22-glassy-sidebar-v10-arastoo.md（同じ作者の V10「Aurora」。Measure／Analyze／Report という業務ダッシュボード型の項目立ては V10 の系譜で、本 V11 はバーガンディ配色＋サブメニュー付きの別バージョン）、notes/2026-11-08-glassy-sidebar-v7-arastoo.md（V7 は明るい背景のピル型ランチャー）、notes/2026-11-15-curved-sidebar-arastoo.md（カーブ形状＋紫グロー）

## 中身

- 濃いバーガンディ（赤紫）の星空のような背景に、細い縦サイドバーがアニメーションで開くデモ。キャプションの売りは「Premium burgundy theme」とスムーズなナビゲーション／ホバーアニメーション
- 初期状態はアイコンのみの細いバーで、展開するとフルナビゲーションになる2段構成（シリーズ共通の作法）
- 展開時の構成：
  - ヘッダー：ワークスペース名「Merlot」＋検索バー（Search...）
  - メニュー：Home、Measure、Analyze、Reduce、Report、Team、Calendar、Inbox
  - Analyze にはサブ項目 Overview／Trends／Benchmarks（入れ子ナビゲーション）
  - フッター：ユーザープロフィール（Ava Patel、merlotapp.app）と「Go Pro」「Upgrade」ボタン
- 画面下部にはコードエディタが映り、React ファイル Dashboard.jsx の import と stats 配列（Total Projects 12／Active Users 1,234／Total Revenue $2,400、いずれも動画内表記のダミー値）が見える

## 学び・所感

- V10「Aurora」のダークブルー＋グラス質感から、V11 はバーガンディ単色テーマへ振り切った配色バリエーション。ワークスペース名 Merlot（ワイン）までテーマで統一しているのが作例らしい遊び
- V10 との差分は、Analyze のサブメニュー（Overview／Trends／Benchmarks）と、Team／Calendar／Inbox の追加、フッターのアップグレード導線（Go Pro／Upgrade）。業務ダッシュボードの標準形にさらに寄せている
- 新しい用語・技法の提示はないため、図鑑カードは追加せずノートのみ（同作者のサイドバー変種の先例どおり）
