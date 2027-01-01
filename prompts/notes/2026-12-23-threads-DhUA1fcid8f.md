---
date: 2026-12-23
platform: threads
post_id: DhUA1fcid8f
author: narra.nro
url: https://www.threads.com/@narra.nro/post/DhUA1fcid8f
title: SNSプロフィール画面の中でキャラが動き出すImage to Videoプロンプト — 参照画像2枚＋15秒ワンカット（Orked Orked）
category: prompts
---

# SNSプロフィール画面の中でキャラが動き出すImage to Videoプロンプト — 参照画像2枚＋15秒ワンカット（Orked Orked）

- 日付: 2026-12-23
- 作者: Orked Orked @narra.nro
- 元ネタ: https://www.threads.com/@narra.nro/post/DhUA1fcid8f（動画投稿。プロンプトは作者のコメント欄返信にあり、投稿一覧のSNIPPETから全文復元）

## 要約

自分のSNSアカウント画面のスクリーンショットと、キャラクター画像の2枚を参照画像として添付し、コメント欄のプロンプトを入れるだけで作るImage to Videoのレシピ。作者は「Muse」を使用し、好みに合わせて変更してよいと案内している。コメント欄では、他プラットフォームでも試せること、参照はThreadsアカウント画面のスクショでよいこと、木をクリスマスツリーに変えるなどの改変例も作者が補足している。

完成動画は、FacebookプロフィールページのUIを「浅い物理的な壁」として扱い、ミニチュアのキャラクターがプロフィール写真の丸枠から這い出してボタン上を歩き、フェアリーライトを飾り、大きなハイビスカスの鉢植えを引きずり出して飾り付け、最後に拍手で画面全体がダークモードに切り替わる15秒のワンカット。

## 仕掛けの要点

- 参照画像の役割分担を明示する: `@image1`＝最初のフレームとページレイアウト（UIの文字と位置を完全保持）、`@image2`＝キャラクター（顔・服装を完全保持）
- キャラクターだけ白黒、ページと小道具はカラーという色の分離で、UI画面の中で人物が際立つ
- UI要素を物理オブジェクトとして扱う: ボタンが足場になり、体重で少し沈む。プロフィール写真の丸枠が「穴」になる
- 秒単位のタイムラインで起承転結を固定する: フック（ライトの玉が飛び出す）→登場→飾り付け→鉢植えのギミック→拍手でダークモード化というツイスト→光るペイオフ
- カメラ固定・カットなし・文字の崩れ禁止を明記し、UI文字の保持を最優先にしている

## プロンプト（コメント欄配布・コピペ用）

自分のアカウント画面とキャラクターに合わせて、SET内の名前・フォロワー数・ボタン名や服装の記述を差し替えて使う。

```text
Image to video
Vertical 9:16, 15 seconds, one continuous shot, locked static camera, no cuts.
Mixed-media "character comes alive inside a phone UI" stop-motion-style video.

REFERENCES:
@image1 = first frame and page layout (Facebook profile page). Keep all interface text and positions exactly.
@image2 = the character. Keep her exact face, white hijab, oversized black sweatshirt, wide-leg jeans, white sneakers and gold necklace. No tote bag.

SET: The Facebook page behaves like a shallow physical wall: night-sparkle cover photo, "add status..." bubble, round profile picture with blue ring, "Orked Orked", "25K followers · 312 following", "Spotify - OrkedOrked", blue "Dashboard" button, grey "Add to story" button, tabs "All, Reels, Photos, Events", "Personal details".

STYLE: She is a miniature real person rendered in BLACK AND WHITE, while the page and props stay in colour. Soft realistic shadows on the page. She stands on the buttons like ledges and UI elements bend slightly under her weight. Playful, handmade, surreal.

0.0-1.0s HOOK: The profile picture fills with a tangled ball of warm fairy lights, which is suddenly tossed out and lands on the buttons. The circle becomes a deep black hole and the "add status..." bubble pops away.
1.0-3.0s: Her white sneakers poke out of the hole first, then she climbs out and hops down onto the "Dashboard" button.
3.0-5.5s: She picks up the fairy lights, playfully gets tangled, then hangs them across the top and right side of the page.
5.5-8.0s: She climbs back into the profile circle head first, legs kicking in the air.
8.0-9.5s: She squeezes out again, pulling a large potted BUNGA RAYA (red hibiscus) plant, far too big for the hole. It pops out with a bounce and the original profile picture returns.
9.5-12.0s: She sets the plant on the right side, taller than her, and decorates it: one giant red hibiscus bloom as the crown, small gold and black baubles, tiny cute cat ornaments.
12.0-13.3s: She steps beside the plant, faces the camera, smiles and raises her hands.
13.3s TWIST: One clap. The whole page instantly switches to dark mode.
13.3-15.0s PAYOFF: Fairy lights and tiny lights in the hibiscus glow warmly, glowing petals and sparkles drift down, she stands proudly and winks.

AUDIO: Cheerful acoustic music with a light gamelan touch, soft pops, fabric rustle, fairy-light clinks, one crisp clap, magical chime. No voice-over.

Avoid: camera movement, scene cuts, face changes, extra characters, warped or misspelled text.
```

## 関連ノート

- [Muse AIでプロンプトだけで作った動画作例 — 暗い車内の夜間シーン（Cael·Louis）](../../video-3d/notes/2026-11-13-threads-Dftt5flkkZa.md) — 同じくMuse系の動画生成作例（こちらはプロンプト未公開）
