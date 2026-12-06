---
date: 2026-12-02
platform: ig
post_id: DgcE3XNB2TT
author: koba_j__
url: https://www.instagram.com/reel/DgcE3XNB2TT/
title: Playwright自動化の壁「ログイン」— 課題5つと解決策（koba）
category: ai-skills
---

# Playwright自動化の壁「ログイン」— 課題5つと解決策（koba）

- 日付: 2026-12-02
- 作者: koba | AI Agent developer @koba_j__
- 元ネタ: https://www.instagram.com/reel/DgcE3XNB2TT/（約112秒、内容はキャプションで確認）

## 要約

Playwright で業務を自動化するとき、いちばんの壁は「ログイン」。よくある5つの課題と解決策。

1. 起動し直すとログインが消える → storageState で保存
2. 最初の state.json は誰が作る？ → 人が1回だけログイン
3. セッションの有効期限 → 実行前にチェックして自動で再ログイン
4. 2段階認証 → TOTP は計算、SMS・プッシュは人に引き継ぐ
5. 秘密情報の扱い → ログイン処理を AI エージェントとは別プロセスに

原則は「API があるなら OAuth、画面しかないなら Playwright」。

## 学び・所感

- ブラウザ自動化の実務で詰まるのは操作ではなく認証、という整理。とくに「ログイン処理をエージェントと別プロセスにする」は秘密情報をモデルに渡さない設計として重要
