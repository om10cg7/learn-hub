# 保留・判断待ちキュー（Muse 運用管理用）

Muse の「振り分け・要約チャット」で発生する **X 取得保留** と **ユーザー判断待ち（追記・回収の申し出）** を一元管理するファイルです。
ユーザーはチャットで `A-01 追記 / A-02 不要` のように ID 指定でまとめて回答できます。

---

## 1. X 取得保留（スマホ側ブラウザ再試行待ち）

> ルール: 1件15分で打ち切り。部分取得のみで本文が取れなかった場合もここに残し、取れた分から短く報告してチェックを `[x]` にする。

- [x] **Q-01** | 2026-11-27 | `@slash1sol` | 2026-11-29 取得完了 → ai-skills にノート化（Anthropic のハーネス設計、3エージェント構成）
- [x] **Q-02** | 2026-11-27 | `@aiongaku_pr` | 2026-11-29 取得完了 → etc にノート化（AI音楽セミナーの宣伝投稿、`2026-11-05-x-2118011157307150507.md`）
- [x] **Q-03** | 2026-11-27 | `@kenichiota0711` | 2026-11-29 取得完了 → ai-skills にノート化（スライド自動生成の仕組み slide-craft）
- [x] **Q-04** | 2026-11-28 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2126527862677409933 | 2026-11-29 取得完了 → ui にノート化＋図鑑カード1枚追加（引用元 @videoai_otaku「動画に使えるUIアニメ20選」、図鑑 全128種）
- [x] **Q-05** | 2026-11-28 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2126190928411177027 | 2026-11-29 取得完了 → ai-skills にノート化（Claude Codeが急にバカになる原因ランキング TOP 10）
- [x] **Q-06** | 2026-11-29 | `@uchita_success` | https://x.com/uchita_success/status/2126588826948977080 | 2026-11-29 取得完了 → ui にノート化＋図鑑カード1枚追加（スライドの動きの名前36、図鑑 全129種）
- [x] **Q-07** | 2026-11-29 | `@po_slide` | https://x.com/po_slide/status/2126951339863478614 | 2026-11-30 取得完了 → ui にノート化（HTMLスライド8つの型・全48種の図解一覧、続編）
- [x] **Q-08** | 2026-11-30 | `@0xPINK3` | https://x.com/0xPINK3/status/2126976714031124721 | 未取得（2026-11-30 と 2026-12-03 朝の再試行で取得失敗・内容未確認のため保留）。重複チェック済み: 一致する既存ノートなし → 2026-12-05 取得完了 → etc にノート化（2025-11-30-x-2126976714031124721.md）
- [x] **Q-09** | 2026-11-30 | `@miyabi_foxx` | https://x.com/miyabi_foxx/status/2126979422574313876 | 未取得（2026-11-30 と 2026-12-03 朝の再試行で取得失敗・内容未確認のため保留）。重複チェック済み: 一致する既存ノートなし → 2026-12-05 取得完了 → ui にノート化（2026-11-29-x-2126979422574313876.md）
- [x] **Q-10** | 2026-12-03 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2127921557767098562 | 2026-12-03 取得完了 → ui にノート化（2026-12-02-x-2127921557767098562.md）
- [x] **Q-11** | 2026-12-04 | `@_creatorzz_` | https://x.com/_creatorzz_/status/2128372486475784616 | 未取得（2026-12-04 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認）→ 2026-12-04 取得完了 → ai-picture にノート化（2026-12-03-x-2128372486475784616.md）
- [x] **Q-12** | 2026-12-05 | `@usa15rokiroki` | https://x.com/usa15rokiroki/status/2128821720115200330 | 未取得（2026-12-05 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認）→ 2026-12-05 取得完了 → ai-picture にノート化（2026-12-04-x-2128821720115200330.md）
- [x] **Q-13** | 2026-12-08 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2129841086726336881 | 未取得（2026-12-08 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認）→ 2026-12-09 取得完了 → ai-skills にノート化（2026-12-07-x-2129841086726336881.md）
- [ ] **Q-14** | 2026-12-12 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2131403878373691611 | 未取得（2026-12-12 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認。使えるタイミングで間隔を開けて再試行）

---

## 2. 判断待ち（ユーザー返答待ちの申し出）

> ルール: 重複投稿の細部追記やシリーズ回収などの提案は、チャット上で長文やボタンを繰り返さずここに追記し、ユーザーへは「`_queue.md` に `A-xx` を追加しました」と1行で通知する。回答済みは `[x]` にして月次などで整理する。

- [ ] **A-01** | 追記提案 | X `@xsmryze`「Claude Code の advisor 構成」→ 既存ノート（`@HeLi8866`）へ細部 1 点（docs 役）を追記するか？
- [ ] **A-02** | 追記提案 | Threads `@brokariim`「アニメ風 UI ライブラリ Sakuga VFX」→ 既存ノートへ公式リポジトリ情報を追記するか？
- [ ] **A-03** | 回収提案 | 「Fable 5.2 プロンプト 100 選」の残り `026〜100` を回収するか？
- [ ] **A-04** | 追記提案 | 2026-11-26提示 | X `@ai_300`「Muse でアニメーション動画を作る無料ツール18個」→ 重複（`@renproton` の18選と完全一致）。`@ai_300` 固有の「作り方6ステップ」を `@renproton` のノート（ai-skills）へ追記するか？
- [ ] **A-05** | 追記提案 | 2026-11-27提示 | X `@angeldot_`「Anthropic 公式リポジトリ7選」→ 重複（`@claudecode84` のノートと上位4件が完全一致）。今回確定した6件分の完全な GitHub パスを `@claudecode84` のノート（ai-skills）へ追記するか？
- [ ] **A-06** | 追記提案 | 2026-11-19提示 | Instagram `@code_and_chill_`「Glass OTP input animation」→ 重複（既存 ui ノート `2026-10-26-otp-verification-ui.md`）。細部3点を追記するか？
- [ ] **A-07** | 追記提案 | 2026-11-21提示 | Instagram `@code_zenith.ai`「ICQR's Magic Tree」→ 重複（既存 etc ノート `@catherinee.md` と同一サイト）。Winter スタイル等の細部を追記するか？
- [ ] **A-08** | 追記提案 | 2026-11-21提示 | Instagram `@kazu_zero_ai`「Higgsfieldが無料で使えます」→ 重複（既存 ai-skills ノート `open-higgsfield-skills`）。細部を追記するか？
- [ ] **A-09** | 追記提案 | 2026-11-16提示 | まと `@mato_11234` の「プロンプトの出所は X で海外の人がやっていたもの」という情報を threads-prompt 40件目のノートへ追記するか？
- [ ] **A-10** | 追記提案 | 2026-11-16提示 | なんとかなる `@nantokanaru_log` の3要素を threads-prompt 40件目のノートへ追記するか？
- [ ] **A-11** | 追記提案 | 2026-11-16提示 | ウキヨ（threads-prompt 33件目）のノートへ、Grok アニメーション化の工程と地元宣伝利用の了承を追記するか？
- [ ] **A-12** | 追記提案 | 2026-11-15提示 | Creative Vaani の Glass アイコン応用例を、既存の Glass Button ノート（uiux.build、ui）へ追記するか？
- [ ] **A-13** | 追記提案 | 2026-11-15提示 | Ruby `@ruby_160.27`「伊藤潤二風」のラベル等を threads-prompt 22件目（Luna）のノートへ追記するか？
- [ ] **A-14** | 追記提案 | 2026-11-14提示 | FOORCE のノート（ai-skills）へ、公式日本語記事のリンクを追記するか？
- [ ] **A-15** | 追記提案 | 2026-11-14提示 | zeeuiux「Landing Page Motion Pack」のノート（ui）へ、Motion Pack の差分3種を追記するか？
- [ ] **A-16** | 追記提案 | 2026-11-25提示 | Instagram `@ui_motion_prompts`「Button Part 7」→ 重複（Button Part 1 のノートと内容同一）。「紙版の言い換え表現」を Button Part 1 のノート（ui）へ追記するか？
- [ ] **A-17** | 追記提案 | 2026-11-26提示 | Threads `@himanshubuilds`「Scrolltide」→ 重複（既存 `@lucass0x`「デザインリソース5選」のノートに収録済み）。価格 $299 とサイト最新実数を追記するか？
- [ ] **A-18** | 追記提案 | 2026-11-29提示 | X `@sumika45379`「papercraft 紹介」→ 重複（既存 ai-skills ノート `@aiadventureryt`、github.com/xikhar/papercraft）。SKILL.md の数値ルール（紙の厚みは主役の高さの1.5〜3%／影の色の決まり／カメラ40〜55度／折り目で立ち上げる／見直し最大3周／書き出しに Python・Playwright・ffmpeg）と導入コマンド `npx skills add xikhar/papercraft` を既存ノートへ追記するか？
- [ ] **A-19** | 追記提案 | 2026-12-11提示 | X `@kawai_design`「Webモーション用語辞典 覚えておきたい20個の呼び方」（2026-12-10、https://x.com/kawai_design/status/2130867604386685145 ）→ 重複（既存 ui ノート `2026-11-20-2123748191615275464.md` と同一タイトル・同一20用語の再投稿）。今回の固有要素「選び方のチェック5点（①出現・強調・状態伝達のどれか決める ②操作の邪魔にならない短さ ③全部を同時に動かさない ④実機で読みやすさ確認 ⑤reduced-motion への対応）」と意図→用語の例（徐々に現れる→フェードイン／横から入る→スライドイン／順番に現れる→スタガー）を既存ノートへ追記するか？
- [ ] **A-20** | 追記提案 | 2026-12-14提示 | Threads `@davidm_ai`「20 animation principles」（2026-12-13、https://www.threads.com/@davidm_ai/post/Dg58g4EClR4 ）→ 重複（同日投稿の Instagram 版と同一内容のクロスポスト、既存 ui ノート `2026-12-13-ig-Dg59-Ltg-Ld.md` に収録済み）。作者返信の学習ページURL https://learning.atheros.ai/concepts/20-animation-ux-principles を既存ノートへ追記するか？
- [ ] **A-21** | 追記提案 | 2026-12-15提示 | Instagram `@aiwithclara`（Clara Parkings）「The Woven Atlas — 紙と糸の世界都市10選」（2026-11-23、https://www.instagram.com/p/DgFDT-kDHKC/ ）→ 重複（既存 prompts ノート `34-aiwithphil-woven-atlas-city-posters.md`＝@ai.withphil の20都市版と同一シリーズ・同一造形レシピの別作者再展開。「CITY」コメントでプロンプト配布の形式も同じ）。今回の固有要素「都市の顔ぶれが異なる10都市（Paris／Venice／Kyoto／Santorini／Istanbul／Prague／Rio de Janeiro／Dubai／New York／Amsterdam。既存と共通は Venice・Kyoto のみ）」「使用ツール表記 VOSU AI（既存は Picsart Flow・GPT Image 2.5）」「1つの再利用しやすいスタイルプロンプトという打ち出し」を既存ノートへ追記するか？

---

## 3. 完了・アーカイブ（直近処理済み）

<!-- 完了したものは日付と結果を1行で残し、必要に応じて削除 -->
