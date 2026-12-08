# learn-hub

Instagram / Threads / X / YouTube の投稿から仕分け・要約した学習ノート集です。
公開ページ: https://om10cg7.github.io/learn-hub/

## フォルダ構成（7カテゴリ）

| フォルダ | 内容 |
|---|---|
| `ui/` | UI/UX デザイン・モーション・ビジュアル大図鑑＆学習ノート |
| `ai-skills/` | Claude Code・AIエージェント・MCP・開発ツール・リポジトリ集 |
| `video-3d/` | AI 動画生成・Remotion・Three.js・Blender・クリエイティブコーディング |
| `prompts/` | 画像・動画生成プロンプト集 |
| `photo/` | 写真撮影・ライティング・カラーグレーディング技法 |
| `music-art/` | 音楽制作・ライブコーディング・サンプリング・アート関連 |
| `etc/` | SNS運用・ビジネス・一般技術解説・その他 |
| `scripts/` | サイト自動ビルド (`build_site.py`)・重複チェック (`check_duplicate.py`) |
| `_queue.md` | X 取得保留・ユーザー判断待ちキュー |

※ `lesson-match-claude-handoff-kit.zip` は引き継ぎ用アーカイブとしてルートに保持しています。

## 自動ビルド・公開の仕組み

- `.github/workflows/deploy.yml` により、`main` ブランチへ push すると GitHub Actions が自動で `python scripts/build_site.py` を実行し、全カテゴリの `index.html` および各ノートの HTML ページを生成して GitHub Pages へデプロイします。
- 各カテゴリ直下の `index.html` はリポジトリ管理対象外（自動生成）です。

## 新規ノート作成・重複チェック

```bash
# 重複チェック（URL またはキーワード）
python scripts/check_duplicate.py "https://x.com/..." "キーワード"

# ローカルで静的サイトをビルド確認（dist/ に出力）
python scripts/build_site.py
```

- 新規ノートのファイル名は `YYYY-MM-DD-<platform>-<post_id>.md` とし、先頭に YAML Frontmatter を付与します。
- サムネイル画像は Base64 で HTML に埋め込まず、`<カテゴリ>/assets/<ノート名>.webp` として保存します。
