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
- [x] **Q-14** | 2026-12-12 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2131403878373691611 | 未取得（2026-12-12 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認。使えるタイミングで間隔を開けて再試行）（2026-12-17 取得完了。本投稿は一言のみで、引用元は既存 ai-skills ノート「Claude Codeで毎回頼まず仕組みにしておく作業16選」（2130517953867309357）と同一のため新規作成なし）
- [x] **Q-15** | 2026-12-17 | `@videoai_otaku` | https://x.com/videoai_otaku/status/2133170583311675865 | 未取得（2026-12-17 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認）→ 2026-12-17 取得完了 → video-3d にノート化（2026-12-16-x-2133170583311675865.md、引用投稿も 2025-11-10-x-2120016052860211550.md としてノート化）
- [x] **Q-16** | 2026-12-17 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2132967703954735189 | 未取得（2026-12-17 の試行時、スマホ側ブラウザが利用不可のため保留・内容未確認。使えるタイミングで間隔を開けて再試行）（2026-12-18 取得完了→video-3d ノート化）
- [x] **Q-17** | 2026-12-19 | `@ClaudeCode_UT` | https://x.com/ClaudeCode_UT/status/2134090115635138631 | 取得完了（2026-12-19 再試行で取得。「スクロールで見せる動き16選」として ui にノート化、図鑑カード追加で153種）
- [x] **Q-18** | 2026-12-20 | `@ai_300` | https://x.com/ai_300/status/2134106446799192157 | 取得完了（2026-12-20 再試行で取得。「UIモーメント36のインタラクション＋アニメーション制作のGitHubツール15選」として ui にノート化、図鑑カード追加で155種）
- [x] **Q-19** | 2026-12-21 | `@kawai_design` | https://x.com/kawai_design/status/2134492324722085939 | 取得完了（2026-12-21 再試行で取得。「プロがAIに伝えているデザインの指示 — 14テーマ・168項目」として ui にノート化、図鑑カード追加で161種）
- [x] **Q-20** | 2026-12-23 | `@Fukugyo_clinic` | https://x.com/Fukugyo_clinic/status/2135299315039883566 | 取得完了（2026-12-23 再試行で取得。「Muse×アフィリエイト AI Affiliate Desk — 入口から書く5役割の設計図」として etc にノート化 `etc/notes/2026-12-23-x-2135299315039883566.md`。引用元の同作者 X Article と同一内容のため1ノートに統合）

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
- [ ] **A-22** | 追記提案 | 2026-12-16提示 | Instagram `@aki_ai_tt`（あき@AI×SNSの先生）「Higgsfieldが無料で使えるようになりました／Open Higgsfield」（2026-12-15、https://www.instagram.com/reel/Dg994rMzB-f/ ）→ 重複（既存 video-3d ノート `2026-11-20-Df9Vz84z1c0.md`＝open-higgsfield-skills 紹介と同一ツール・同一4ステップ・同一の例文「40代ママ向け30秒動画」。A-08 と同系統の別作者再展開）。今回の固有要素「Claude Codeで使えるスキル37個という数」「Codexでも同じように使えるという言及」「上位プラン月2万円近く（$99）という価格表記（既存ノートは約50ドル、どちらも投稿内表記・裏取りなし）」「導入マニュアルの中身（GitHubリンク／ComfyUIをPCに入れる手順／Cloudで借りる手順／Claude Codeに送る文面）」を既存ノートへ追記するか？
- [ ] **A-23** | 追記提案 | 2026-12-17提示 | X `@kaigooddev`（Kai Good）「40 MOTION STUDIES／アニメーションリポジトリ13選」（2026-12-17、https://x.com/kaigooddev/status/2133185196740817114 ）→ 重複（既存 video-3d ノート `2026-12-14-x-2132415924561121647.md`＝@Ethanm876「AIエージェント向けオープンソース・アニメーションリポジトリ14選」の1〜13と順序まで完全一致。既存側の14件目 blender/blender のみ今回なし）。今回の固有要素「13件すべての完全なGitHubパスと一言説明（Remotion Skills＝Claude Code用動画制作スキル、Motion Canvas＝コードで描くアニメーションキャンバス、Motion＝Reactアニメーションの定番、Ola＝数字カウントアップ専用、Anime.js＝軽くて直感的、Manim＝数学アニメーションエンジン、Shifty＝トゥイーンエンジンの教科書、Two.js＝2D描画API、Lottie Web＝After Effects JSON再生、TweenJS＝古典的トゥイーンライブラリ、LUME＝3D Webコンポーネント、gifenc＝GIFエンコーダー、Konva＝Canvas 2Dフレームワーク。既存ノートはリンクが途中で切れた状態で収録）」「40のアニメーションを20秒に詰めた見本動画（13件×3周＋LOOP）」「AIへの頼み方：『もっと高級に』と10回言うより気に入った1カットをスクショして送る。例『添付動画のように再生数にオドメーターローリングを入れて。0.6秒、easeOutExpoで』（04の再生数0→12,480が0.6秒）。数値（時間・イージング）を指定すればAIは迷わない」を既存ノートへ追記するか？
- [ ] **A-24** | 追記提案 | 2026-12-21提示 | Instagram `@hataraku_writer`（まな）「Claudeに動画編集を丸投げする、ズルいプロンプト3つ」（2026-12-16、https://www.instagram.com/reel/DhAjaz3P8_y/ ）→ 重複（同作者の既存 video-3d ノート `2026-12-14-ig-Dg7Z0f7zGrY.md`「Claudeで動画編集する設定6手順」とほぼ同一内容の再展開。フォルダ3つ・道具5種・style.md・DM配布まで一致）。今回の固有要素「プロンプト3つの役割分担の明示（①道具をそろえる ②お手本を覚えさせる ③編集を任せる）」「動画内で3プロンプトの文面要旨が画面表示される点（①このフォルダで動画編集ができるように Remotion、HyperFrames、FFmpeg、Whisper、yt-dlp を入れてください ②下のリンクは私が好きな動画です。共通する作りを調べて決まりを style.md に保存してください。丸写しではなく自分の形にしてください ③「素材」フォルダの新しい動画を style.md の決まりで編集してください。無音を切って字幕を付け「完成」フォルダに保存してください）」「フォルダ名が 参考／書き出し から お手本／完成 に変わっている点」を既存ノートへ追記するか？

- [ ] **A-25** | 追記提案 | 2026-12-21提示 | X `@awe0_io`（阿零）「AIに高度な文字アニメーションを作らせるオープンソース8ライブラリ」（2026-12-20、https://x.com/awe0_io/status/2134542691224727647 ）→ 重複（既存 video-3d ノート `2026-12-20-x-2134663959445701115.md`＝@Ethanm876「テキストアニメーション22ライブラリ＋text-motion 36」と同一内容の別作者再展開。8件は既存22件の4〜11と順序まで一致し、動画「36 Ways to Move a Word」も Typewriter〜Ring の同一36種）。今回の固有要素「8件すべての完全なGitHubパス（greensock/GSAP、DavidHDev/react-bits、magicuidesign/magicui、ibelick/motion-primitives、imskyleen/animate-ui、nolly-studio/cult-ui、shshaw/Splitting、mattboldt/typed.js。既存ノートは6〜11の6件がリンク途中で切れた状態で収録）」を既存ノートへ追記するか？

- [ ] **A-26** | 追記提案 | 2026-12-22提示 | X `@amananimates`（Aman Singh）「UI/UX designers thank me later」（2026-12-21、https://x.com/amananimates/status/2134949231303803287 ）→ 重複（既存 ui ノート `2026-11-18-2122800357965213986.md`＝@lucass0x「デザインリソース5選」に scrolltide.co 収録済み。@maarcoofdezz「デザイナー向けリソース14選」にも含まれる。同一ツールの別作者紹介で、本文は scrolltide.co/components へのリンクのみ。A-17 と同系統）。今回の固有要素「コンポーネントページ scrolltide.co/components への直接リンク」「見本動画（10秒、2列×3行）のUIコンポーネント6種の具体例（①3Dガラス質キーキャップ『SCROLL』虹色屈折エッジでゆっくり3D回転 ②粒子ドットでできた回転する地球儀 ③ピル型ボタン『Home』家のアイコン＋回転する虹色グラデーションのリング ④AIチャット用ツールバー：クリップ／きらめき／送信ボタン ⑤ダーク・ライト切替トグル：ドット絵の月⇔太陽でノブがスライド ⑥ピル型タブバー Work／Studio／Journal／Contact、ガラスのレンズ型ハイライトがスライドしキャプション『Click a tab, drag the lens, or use ← →』）」を既存ノートへ追記するか？

- [ ] **A-27** | 追記提案 | 2026-12-22提示 | Instagram `@muntasirliton`（Muntasir Liton。画面・キャプション表記は `@litonhossan`）「8 Button Styles for 2026–27」（2026-12-21、https://www.instagram.com/reel/DhPgNofOHHf/ ）→ 重複（既存 ui ノート `2026-11-14-button-styles-8-ale.md`＝@ale.uiux「ボタンスタイル8種（2026-27トレンド）」と同一タイトル・同一8種・同一順序の別作者再展開。「DESIGN NOTES / UI」表記、グリッドで1つずつハイライトして一言定義を出す構成まで一致）。今回の固有要素「使い分けの言い換え（Glass＝写真や色の上に／Liquid glass＝背景が動くときに／Neumorphism＝柔らかくミニマルな画面に／Neo-brutalism＝大胆なブランドに／Aurora glow＝AIアクションに／Clay＝遊び心のあるプロダクトに／Tactile 3D＝タップが本物らしく感じられるべきときに／Morphing＝クリックを即時フィードバックに変える）」「8種すべてを実際に押して見せる実演（見た目だけでなく押した感触の違いを見せる）」「明るいピーチ色背景版の作例（既存は暗背景）」「ボタン文言の対応（Get started／Continue／Play／BUY NOW／Generate／Join／Start／Send）」を既存ノートへ追記するか？

- [ ] **A-28** | 追記提案 | 2026-12-23提示 | X `@shikamarurobo`（福田卓馬）「UIパーツの名前 16選 ― 名前で頼めば、Claude Codeが一発で画面を組める」（2026-12-23、https://x.com/shikamarurobo/status/2135495847832072492 ）→ 重複（既存 ui ノート `2026-12-15-x-2132727373955248180.md`＝@UT_Codex「アプリの画面パーツの名前100選」に16種ほぼ全て収録済みで、既存 ui ノート `2026-12-22-x-2135215281568133572.md`＝@motohake「UIパーツ指示 辞典32個」とも13種が重なる。テーマ・切り口も「名前で頼む」で同一）。今回の固有要素「@motohake 32個にない3種（タブ＝内容をタブで切り替え、パンくずリスト＝今いる場所を階層で上に並べる、ページネーション＝一覧をページ番号で分ける）」「ステッパーの意味の違い（@motohakeは人数などの−＋増減入力、今回は入力の手順を今何番目かで見せるステップ表示）」「フローティングボタンは右下の丸ボタンからメニューを広げる形（スピードダイヤル寄り）、チップは条件を小さなタグで選ばせる形という指示例の言い換え」を @motohake のノートへ追記するか？

- [ ] **A-29** | 追記提案 | 2026-12-24提示 | Instagram `@thesanskaarsingh`（Sanskaar Singh）「Claude Motion Pack — LPアニメーションプロンプト15種」（2026-12-22、https://www.instagram.com/p/DhQEgdME8WD/ ）→ 重複（既存 ui ノート `2026-10-29-landing-page-motion-pack.md`＝@zeeuiux「Landing Page Motion Pack（LP用モーション12種／Claude生成）」と同一シリーズの別作者再展開。15種中12種が既存12種と1対1対応：Blur-in hero≒Hero reveal／Word swap≒Word rotator／Live order feed≒Sale pings／Review deck≒Review shuffle／Number roll≒Count-up stats／Bento snap≒Bento build／Ghost cursor≒Cursor tour／Path draw≒Process draw／Glow-up slider≒Before / after／Price flip≒Price roll／Win table≒Us vs them／Confetti click≒Click → success。コメント「PACK」でDM配布の形式も同じで、プロンプト本文は投稿内にない）。今回の固有要素「既存12種にない3種（Logo marquee＝ロゴが流れる帯、AI chat reply＝料金説明をAIチャットの返信風に見せる、Spotlight cards＝ホバーでスポットライトが光るカード）」「15種の言い換え名とセクション対応」「最終枚の208ページ『AI Engineering Complete Notes』ebook宣伝（コメント『EBOOK』、末尾1行言及のみ）」を既存ノートへ追記するか？

- [ ] **A-30** | 追記提案 | 2026-12-24提示 | Instagram `@ryu_ai40`（りゅう｜53歳倒産→AIで人生再構築）「Muse完全体に近付くスキル10選」（2026-12-23、https://www.instagram.com/reel/DhSdN65K7eT/ ）→ 重複（既存 video-3d ノート `2026-12-10-x-2130919621230546955.md`＝@icemilk007「Museに追加するGitHub制作ツール20個」の部分集合。10件すべて既収録：Anatomy Reveal／Motion Design Skill／hairline／Three.js／React Three Rapier／React Postprocessing／three.quarks／Remotion Skills／Librosa／WhisperX。導入方法「GitHubのURLを貼って指示」も同一で、リンク・導入方法はコメント「すきる」でDM配布のため投稿内にない）。今回の固有要素「10件の日本語の言い換え説明（例：Motion Design Skill＝ディズニーアニメの自然なプロっぽい動き、React Postprocessing＝背景のボケを入れて映画風3D映像に仕上げる、three.quarks＝光の粒や火花が飛び散る特殊エフェクト）」「AI動画編集を頼みたい人向けという切り口と商品写真のパーツ分解・ロゴやイラストを動かす表現・3D空間のカメラワーク・音ハメ・字幕作成という用途整理」を既存ノートへ追記するか？

- [ ] **A-31** | 追記提案 | 2026-12-24提示 | Instagram `@ai.asap.kr`（ASAP | AGI Soon As Possible）「Meta Muse Video 2 公開 — 動画AIブラインド評価1位」（2026-12-17、https://www.instagram.com/p/DhDLpx3CMds/ 、カルーセル8枚）→ 重複（既存 ai-skills ノート `2026-12-17-ig-DhCz_bIk94G.md`＝@foorce.studio「Meta『Muse Video 2』『Muse Image 2』発表」と同一公式発表の別作者解説。同日投稿で、最大30秒の音声付き生成・参照素材・一貫性・複数シーン・延長／部分編集・Muse／API提供という核は一致。こちらは Muse Image 2 には触れていない）。今回の固有要素「Artificial Analysis Video Arena（人の投票によるブラインド評価）の数値：音声付き生成部門1,260点で1位、2位 PixVerse V7 1,209点と51点差。動画編集部門も1,255点で最高だが2位 HappyWan 1,245点とは誤差範囲内（出典は Meta公式発表・Artificial Analysis Video Arena と明記、投稿内表記）」「生成尺の下限4秒（4〜30秒）」「Meta Model API 価格は動画1秒あたり0.08ドル」「最後の場面から途切れなく続ける延長と、画像・動画・音声を参照して同じ人物・同じ声を保つ点の言い換え」「作例の顔ぶれ（ふわふわした生き物が晴れた街・水中・雨の夜・カートゥーン砂漠を歩く／ドラゴンとゴリラの戦いを音声付きで生成／リビング浸水の編集／写真からプール飛び込み／3Dから実写風の崖ダイブ／クレイアニメ風の猫とネズミのチーズ盗み）」を既存ノートへ追記するか？

- [ ] **A-32** | 追記提案 | 2026-12-24提示 | Instagram `@ductuyendesign`（DucTuyen Design）「Button Styles — 8 ways to make a click feel different」（2026-12-22、https://www.instagram.com/reel/DhQKMZjBoMl/ ）→ 重複（既存 ui ノート `2026-11-14-button-styles-8-ale.md`＝@ale.uiux「ボタンスタイル8種（2026-27トレンド）」と同一8種・同一順序の別作者再展開：Glassmorphism／Liquid Glass／Neumorphism／Brutalism／Aurora Glow／Claymorphism／Tactile 3D／Morphing。ボタン文言も A-27 の @muntasirliton 版と同一対応 Get started／Continue／Play／BUY NOW／Generate／Join／Start／Send。A-27 と同系統の3例目）。今回の固有要素「白地ドット背景に2×4グリッドで並べ、カーソルで順にホバー・クリックしてマイクロアニメーションを見せる構成（画面表記 MICRO-INTERACTIONS）」「各ボタンの動きの具体例（Glassmorphism＝半透明オレンジの塊、Liquid Glass＝波打つ液体フィル、Neumorphism＝Play／Pauseの柔らかい窪みトグル、Brutalism＝ハードシャドウの押し込み、Aurora Glow＝脈打つネオンの輪郭、Claymorphism＝暗いピル型、Tactile 3D＝深い押し込み、Morphing＝チェックマークへ変形）」「名称が -morphism のフル表記である点」を既存ノートへ追記するか？

- [ ] **A-33** | 追記提案 | 2026-12-24提示 | Instagram `@kano_fuku.gyo`（かの＠50代主婦の知識0からAI活用）「今すぐ Museに入れるべき無料ツール20選」（2026-12-17、https://www.instagram.com/reel/DhDIX8syzeu/ ）→ 重複（既存 video-3d ノート `2026-12-10-x-2130919621230546955.md`＝@icemilk007「Museに追加するGitHub制作ツール20個」と同じ「20選」の別作者再展開。動画で紹介する5件のうち4件は既収録：motion-design-skill／Blender／librosa／WhisperX。残り1件 HyperFrames は既存20件にないが @hataraku_writer「Claudeで動画編集する設定6手順」ノートに収録済み。20件全部の入れ方と頼み方例文はコメントキーワードでDM配布のため投稿内にない。A-30 と同系統）。今回の固有要素「5件の日本語の言い換え説明（motion-design-skill＝AIが動きの基本を覚えて自然できれいな動きに、Blender＝360度回る商品紹介動画、HyperFrames＝文章を渡すだけで動く図解動画に、librosa＝音楽に合わせて映像を切り替える作業をおまかせ、WhisperX＝話すタイミングに合わせた字幕で『一番すごい』と評価）」「無料ツール20選早見表の提示と、PC苦手な50代向けという切り口」を既存ノートへ追記するか？

- [ ] **A-34** | 追記提案 | 2026-12-24提示 | Instagram `@benzain_`（ベンゼイン）「HiggsfieldにMuse Video 2登場 — 写真1枚＋シンプルな指示でテレビニュース風動画」（2026-12-19、https://www.instagram.com/reel/DhIPdcrzAHj/ 、#PR表記あり）→ 重複（既存 ai-skills ノート `2026-12-17-ig-DhCz_bIk94G.md`＝@foorce.studio「Meta『Muse Video 2』『Muse Image 2』発表」と同一ツールの別作者紹介・PR。A-31 と同系統）。今回の固有要素「Higgsfield でも Muse Video 2 が使えるようになった点（既存ノートの提供形態は Muse／API／Instagram等で Higgsfield の記載なし）」「新規ユーザー全員7日間無料というPR表記（コメント『MUSE』でDMリンク配布、条件・期限は投稿内に詳細なし）」「シンプルなプロンプト例：自分の写真1枚＋『テレビのニュースみたいにして』でニュースキャスター風の実写動画、『10年前のiPhoneで撮ったみたいな動画』という質感指定の作例」「複雑なプロンプトは不要でシンプルなほどよく、時代背景・カメラの質・シーン切り替え・人間の表情・演技までモデルが内容を理解して合わせるという主張（投稿内表記・販促主張で裏取りなし）」を既存ノートへ追記するか？

---

## 3. 完了・アーカイブ（直近処理済み）

<!-- 完了したものは日付と結果を1行で残し、必要に応じて削除 -->
