---
name: codex-editorial-images
description: >-
  Generate the editorial diagram PNGs that notes articles require by delegating
  to the local `codex` CLI, which has a built-in image_gen tool. Use this
  whenever an article needs the 3 editorial figures from
  `templates/editorial-image-generation-prompt.md`, or whenever the user asks to
  create/generate images, diagrams, figures, thumbnails, or `[図解N]` artwork for
  a note — and no direct image-generation tool is available to Claude itself.
  Claude Code cannot generate raster images on its own; `codex exec` can. This
  skill wraps that call so an article can be finished end-to-end (draft →
  generate PNGs → embed → commit).
---

# codex-editorial-images

Claude Code 自身には画像生成ツールがありません。一方、ローカルの **`codex` CLI（ユーザーのサブスク）には `image_gen` ツールが組み込まれており、本物のラスター画像 PNG を生成できます**。このスキルは `codex exec` を通じて、ノート記事が必要とする editorial 図解 PNG を作るための手順です。

## 前提

- `codex` がインストール済みでログイン済みであること（`codex --version` / `~/.codex/auth.json`）。画像生成はユーザーのサブスク枠を消費する。
- ノート記事の図解ルールは `templates/editorial-image-generation-prompt.md` と `AGENTS.md` が定める。技術ノートは **本文中の `[図解1]`〜`[図解3]` の位置に、世界観を統一した 3 枚の 16:9 PNG** を差し込み、`<slug>-figure-1.png`〜`-3.png` の名前で保存、`og:image` は 1 枚目を指す。

## 呼び出しパターン

1 回の `codex exec` で 1 枚の PNG を生成し、目的パスへ保存させるのが最も確実（ファイル名を決め打ちできる）。`codex` はサンドボックス制約があるので `--sandbox workspace-write --skip-git-repo-check` と、書き込み先を含む作業ディレクトリ `-C <dir>` を渡す。stdin を待たないよう `< /dev/null` を付ける。

```sh
codex exec --sandbox workspace-write --skip-git-repo-check -C <ABS_ARTICLE_DIR> \
"Generate ONE 16:9 editorial diagram as a PNG and save it to <ABS_PATH>.png.

STYLE (keep identical across all 3 figures of this article): 幾何学図形・大きな余白・限定的な配色のミニマルで硬質な編集デザイン。淡い生成りの背景、細い外周ボーダー、下部に中央揃えの短いキャプション。AIテンプレ的な『白い角丸カード横並び』や『①②③+矢印のステップフロー図』は禁止。

CONTENT (figure N of 3): <この図で伝える1メッセージ。箇条書きは最大3項目・各1行>
CAPTION (bottom, centered, Japanese, one short line): <キャプション文>

Output exactly one image, save to the path above, then stop." < /dev/null
```

- 生成後、`codex` は自分の `~/.codex/generated_images/...` に作ってから指定パスへ `cp` することが多い。**必ず保存先の存在とサイズ・寸法を検証する**（`file <path>` で `PNG image data, 1672 x 941` 等）。
- 3 枚は「同じ 1 人のデザイナーが連続で作った」ように見せる。上記 STYLE ブロックを 3 回とも同一文言で渡すこと。装飾密度のばらつきを避ける。
- 1 メッセージ原則を守る。1 枚に複数トピックを詰めない。

## 記事への組み込み（AGENTS.md 準拠）

1. 記事本文を先に書き、図を置きたい位置に `[図解1]` `[図解2]` `[図解3]` を入れる。
2. 各プレースホルダの狙いを CONTENT に落として、上のコマンドを 3 回実行し `<slug>-figure-1.png`〜`-3.png` を作る。
3. 各 `[図解N]` を `<figure class="editorial-diagram"><img src="<slug>-figure-N.png" alt="..."><figcaption>...</figcaption></figure>` に置換する（一覧生成 `src/lib/notes.ts` は `editorial-diagram` クラスの figure を優先してサムネにする）。
4. `<meta property="og:image" content="<slug>-figure-1.png" />` を設定。
5. 旧来の概念 SVG（`*-diagram.svg` 等）は残さない。
6. `npm run build` で一覧に載ることを確認してから commit / push。GitHub Pages が自動公開するため、**画像が揃うまで push しない**。

## 注意

- 生成物は AI 画像。誤情報を含む文字が焼き込まれることがあるので、図中テキストは目視確認する。必要なら CONTENT の "Text (verbatim)" に正しい文言を明示して作り直す。
- 失敗時（NO image / パス無し）は STYLE/CONTENT を短くして再実行する。`codex exec resume --last` で続きを頼むこともできる。
