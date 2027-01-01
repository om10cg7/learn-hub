---
date: 2026-12-23
platform: threads
post_id: DhSQD2UgNpe
author: "@growthflo"
url: "https://www.threads.com/@growthflo/post/DhSQD2UgNpe"
title: "Agent Swimlane Card — 閉じれば2行、開けばエージェントのスイムレーン（Flo / affectUI）"
category: ui
---

# Agent Swimlane Card（affectUI）

- 作者: Flo（@growthflo、「agent-ready UI library」を名乗るアカウント）
- 投稿日: 2026-12-23
- 元投稿: https://www.threads.com/@growthflo/post/DhSQD2UgNpe
- コンポーネント配布先（作者返信）: https://www.affectui.com/components/agent-swimlane-card

## 趣旨

AIエージェント向けUIライブラリ「affectUI」の新コンポーネント「Agent Swimlane Card」の紹介動画。複数のエージェント（とそのサブエージェント）が受け渡しながら進めるタスクを、普段は2行の小さなカードで見せ、クリックで開くとエージェントごとのスイムレーン（横帯のタイムライン）に展開する。受け渡し（handoff）はレーンからレーンへ、最後はオーケストレーターへ戻る線として描かれる。

閉じた状態の見本（サムネイル）: 1行目にタスク名「Pricing Page」と進捗バー・30%・…メニュー、2行目に今担当しているエージェント「Builder」と経過時間「11 s」、右下に参加エージェントのピクセルマークが並ぶ。

## 使いどころ（配布ページの整理）

- 使う場面: オーケストレーターが計画して渡し、作業が戻ってくるような、エージェント間を移動するタスクを、リスト・ボード・サイドパネルの小さなカードで見せたいとき。今誰が担当か、誰が並行して動いているか、次に何が来るかを見せたいとき。詳細は必要なときまで隠しておきたいとき（1クリックでレーンが開く）。
- 使わない場面: 時間のないサブタスク一覧なら Agent Task Card、ワークスペース全エージェントの直近30分＋承認なら Agent Lanes、分岐と承認ステップのあるプロセスなら Handoff Swimlanes、と同ライブラリ内の使い分けが示されている。

## 導入とデータの形

- affectUI Pro の一部。導入: `npx shadcn@latest add https://www.affectui.com/r/agent-swimlane-card.json`、import は `@/components/ui/agent-swimlane-card`。要件は React 19。
- `agents`: `{ id, name, color? }` の配列で、1人1レーンを上から順に（オーケストレーターが先頭）。ピクセルマークは id から、色はパレットから自動で決まる（指定も可）。
- `steps`: `{ id, agent, label, start, end?, icon?, from? }` の配列で、1ステップ1バー。時刻は実行開始からの秒数。`end` がなければ時計と一緒にバーが伸びる。
- `from`: そのステップへ受け渡した前のステップの id（複数可）。それぞれ線が引かれ、受け渡しとして数えられる。
- その他: `title`（タスク名、開閉で共通の1行目）、`time`（実行開始からの秒数＝経過時間表示）、`running`（カード自身で時計を進める）、`progress`（0–1、なければ「今」より前の計画量から自動算出）、`span`（レーン全幅で見せる秒数、既定18。カードが狭いとバーは縮めず見せる時間幅を減らす）、`priority`（urgent/high/medium/low、信号バーと名前で表示）、`menu`（…ボタンの項目、なければボタン自体が出ない）、`open / defaultOpen` と `onOpenChange`（開閉の制御、Escapeでも閉じる）。

## 配慮点（配布ページの整理）

- アクセシビリティ: 閉じたカード全体が `aria-expanded` 付きの1つのボタンで、読み上げ名にタスク・進捗%・担当者と作業・経過時間・優先度・「レーンを表示」が入る。レーンはスクリーンリーダー向けにリストとしても用意され、エージェント・ステップ・状態・受け渡し元が読める。色は言葉の補助に徹し、フォーカスリングはキーボード操作時だけ出る。
- レスポンシブ: 380pxまでは全幅、狭いカードは同じ大きさのまま見せる時間幅を減らす。320px未満で4つの値のアイコンが消え、250px未満で進捗バーが消えて%だけ残る。長いタイトル・名前・ラベルは…で省略。RTLでも反転するが時間は左から右のまま。ライト／ダークは祖先要素の `dark` クラス等で切り替わる。

## メモ

- 同作者の既存ノート「affectUIのエージェント用コンポーネント5種」（2026-12-14）の5種（Agent Mailroom／Agent Lanes／Belief Trail／Agent Steering／Autonomy Dial）には含まれない新作。Agent Lanes が「全エージェントの現在地」なのに対し、こちらは「1タスクの受け渡しの流れ」をカードに畳む部品で、主客が違う。
- 図鑑照合: 単一コンポーネントの紹介で用語集ではないため照合対象外（168種のまま）。

## 関連ノート

- [affectUIのエージェント用コンポーネント5種](2026-12-14-ig-Dg6-5Tljd1t.md)（ui）: 同作者・同ライブラリの先行5種。状態の可視化と人間の介入点という共通の狙い。
- [図解の名前24選](2026-11-16-diagram-names-24-showheyohtaki.md)（ui）: スイムレーン図（担当ごとのレーンで手順を分ける）という図解名の収録先。こちらはその図解を実時間で動くカード部品にしたもの。
