---
date: 2026-12-13
platform: ig
post_id: Dg4afybzRiV
author: "@code.xr"
url: "https://www.instagram.com/reel/Dg4afybzRiV/"
title: "Login Animation — パスワード強度と完了状態まで動く登録フォーム（Arastoo）"
category: ui
---

# Login Animation — パスワード強度と完了状態まで動く登録フォーム（Arastoo）

- 出典：Instagram @code.xr（Arastoo）のリール「Login Animation」（2026-12-13投稿）
  - https://www.instagram.com/reel/Dg4afybzRiV/
  - 内容は動画解析で確認。実装は React.js / CSS3 / HTML5、ソースコードは「Code」コメントで配布の形式（投稿内にコード本文はなく、コピーボタン対象外）
- 関連：notes/2026-10-17-glassy-login-form-v3-arastoo.md（同じ作者のグラス質感ログイン）、notes/2026-11-12-lamp-login-v5-arastoo.md（ランプ演出のログイン V5）

## 中身

- 「Join Code XR」のサインアップカードを操作するデモ。メール欄（hello@codexr.ui.com は動画内表記のダミー値）とパスワード欄が並ぶ
- パスワード入力に合わせて強度インジケーターが更新され、弱いときは「Weak. Add 1 more word.」、強いときは「Strong. Long beats clever.」と一言アドバイスまで切り替わる
- 「Create account」ボタンはホバー／クリックでアニメーションし、押すとローディング状態（Creating account）を経て、緑のチェック付き完了表示（Account created）に変わる
- 下部には「Already have an account? Log in」の導線。画面下にはコードエディタが映り、framer-motion と lucide-react を使った React 実装の一部が見える（映っているコードは StatCard など別コンポーネントの断片）

## 学び・所感

- ログイン／登録フォームの「入力中→送信中→完了」の3状態を、強度メーターの文言変化とボタンの状態遷移で一続きに見せる作例。状態ごとにフィードバックの言葉を変えるのが手触りの肝
- 同作者のログイン系（グラス質感 V3、ランプ V5）と比べると、質感や演出小物ではなく状態遷移の気持ちよさに寄せた別バージョン
- 新しい用語・技法の提示はないため、図鑑カードは追加せずノートのみ
