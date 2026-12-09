---
date: 2026-12-08
platform: ig
post_id: "DgsO-qHhhG7"
author: "@elasthic.motion"
url: "https://www.instagram.com/reel/DgsO-qHhhG7/"
title: "Claude が Blender でコードだけで構築した日本の路地（elasthic）"
category: video-3d
---

# Claude が Blender でコードだけで構築した日本の路地

- 作者: elasthic | visual systems（@elasthic.motion）
- 投稿: https://www.instagram.com/reel/DgsO-qHhhG7/ （2026-12-08）

## 概要

Claude が Blender で日本の路地（夕景、雨上がりの濡れた路面にネオンが反射するシーン）をレイヤーごとに構築した作例。すべてコードで生成されており、スキャンデータやダウンロードしたテクスチャは使わず、AI動画生成でもない点が強調されている。

唯一の例外がカラスで、モデルと基本アニメーションは VFX Grace の素材を使い、演技（パフォーマンス）と飛行経路は Claude が追加したとのこと。

プロジェクトフォルダはコメント「FOLDER」で案内される $35 の有料販売（投稿内表記）。

## 制作ブレイクダウン（8工程、数値は動画内表記）

1. **Model**: 5,800 メッシュ
2. **Color**: 627 マテリアル
3. **Texture**: コードで描いたロードマップ
4. **Materials**: 14,097 シェーダーノード
5. **Sky**: レイマーチングの雲
6. **Lights**: 176 個のライトを1つずつ配置
7. **Air**: ヘイズと太陽光線
8. **Rain**: シミュレーションした水

## ポイント

- テクスチャまでコード描画、空はレイマーチング、雨はシミュレーションと、素材に頼らず手続き的に積み上げている。
- ライト176個を個別配置するなど、コード生成でありながら細部の作り込み量で見せる構成。
