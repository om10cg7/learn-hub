---
date: 2026-09-24
platform: threads
post_id: "Ddqoc5TCYf6"
author: "@hide_aruganadesign"
url: "https://www.threads.com/@hide_aruganadesign/post/Ddqoc5TCYf6"
title: "Sunoプロンプト設計 ― ジャンル名でなく要素を言語化する10項目フレーム"
category: prompts
---

# Sunoプロンプト設計 ― ジャンル名でなく要素を言語化する10項目フレーム

ひで（@hide_aruganadesign）が、AI 音楽生成 Suno 向けのプロンプト設計をまとめた投稿（画像1枚＋作者の自己返信4件で詳細を展開）。核となる考え方は「『ジャンル名』より、その音楽を作っている要素を言語化すること」。要素を分解して指定すれば、ロック・ファンク・ジャズ・Hip-hop・EDM・J-POP・歌謡曲・アニソンなど幅広いジャンルに応用できる、という主張。

## 設計フレーム（10項目）

プロンプトは次の順番で考える。全部入れる必要はなく、「変えたい音」だけ具体的に指定すればよい。

1. Genre｜ジャンル
2. Tempo｜テンポ・BPM
3. Groove｜リズムフィール
4. Timing｜タイミング（ビートに対する前後感）
5. Instruments｜楽器構成
6. Playing Style｜奏法
7. Tone / Texture｜音色・質感
8. Arrangement｜アレンジ
9. Vocal｜ボーカル
10. Production / Mix｜ミックス・音響

## ジャンル別テンプレート（自己返信より・要点）

各ジャンルとも「ジャンル名 → BPM帯 → グルーヴ／タイミング → 楽器 → 奏法・質感 → アレンジ・音響」の順で英語タグを並べる形式。

- **FUNK**: Funk、100–110 BPM、Loose pocket、Behind the beat。Bass/drums/guitar/keys、フィンガースタイルベース、ゴーストノート、ドライなスネア、ウォームな音色、シンプルでグルーヴィなアレンジ、ライブ感
- **ROCK**: 90s British rock、120–140 BPM、Driving rock groove、ややビハインド。エレキギター／ベース／ドラムス、オープンコードとパワーコード、クランチーなギタートーン、アンセミックなアレンジ、男性ボーカル、生バンド感のあるラフなサウンド
- **JAZZ**: Modern jazz、80–120 BPM、Swing feel、Laid-back timing。ピアノ／アップライトベース／ドラムス、ブラシドラム、ウォーキングベース、ウォームなアコースティックトーン、ミニマルなアレンジ、自然な室内音
- **CITY POP**: Japanese city pop、100–120 BPM、Tight groove、ジャスト〜ややビハインド。エレキギター／Rhodes／ベース／ドラムス、クリーンギター、スムーズな鍵盤、明るくクリアな音色、磨き上げたアレンジ、光沢のある80年代プロダクション
- **HIP-HOP**: Boom bap hip-hop、80–100 BPM、Sample-based groove、Behind the beat。ドラムス／ベース／サンプル、チョップしたサンプル、ダスティ＆バイナル質感、ミニマルなアレンジ、ラフでグリッティなプロダクション
- **EDM**: Progressive house、124–128 BPM、Four-on-the-floor、Tight timing。シンセ／ベース／ドラムス／パッド、サイドチェインしたベース、リードシンセ、広く明るいサウンド、ビルドアップとユーフォリックなドロップ、モダンでパワフルなプロダクション
- **BALLAD**: Emotional ballad、60–80 BPM、Spacious rhythm、Natural timing。ピアノ／ストリングス／アコースティックギター、柔らかい演奏、ウォームな音色、緩やかなダイナミクスの盛り上がり、親密なボーカル、自然なリバーブ

## 要点

- 「ジャンル名を書く」から「ジャンルを構成する要素（テンポ／グルーヴ／タイミング／楽器／奏法／音色／アレンジ／ボーカル／ミックス）を分解して指定する」への転換が主題。特に Groove と Timing（ビートの前後感）を独立項目として立てる点が特徴
- テンプレートはそのまま Suno のスタイル欄に貼れる英語タグ列の形式で配布されている
- 仕分け理由: AI 生成（音楽）のプロンプト設計フレームとテンプレートの配布が主題であり、ツール紹介や写真技法ではないため threads-prompt
