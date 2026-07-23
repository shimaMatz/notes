---
name: repo-study-issues
description: >-
  Turn an unfamiliar codebase into a structured set of learning topics and file
  them as `質問:` Issues on the shimamatz/notes repository so they become article
  requests. Use this whenever the user points at a repository (a GitHub URL, a
  local clone, or "this repo") and says they want to study it, understand it,
  learn from it, break it into topics/議題, or that it is far from their tech
  stack and hard to grok. Also trigger when the user asks to "create Issues" or
  "record topics" from a project for later article generation. This skill only
  files the Issues; the notes repo's own article-generation flow (AGENTS.md /
  EDITORIAL_POLICY.md) later turns each Issue into an Astro HTML study note.
---

# repo-study-issues

未知のリポジトリを「学習議題」に分解し、`shimamatz/notes` の `質問:` Issue として登録するためのワークフローです。登録した Issue は、ノートリポジトリ側の記事生成フロー (`AGENTS.md` / `EDITORIAL_POLICY.md`) によって Astro 上の HTML ノートへ変換されます。

自分の技術スタックから離れたコードベースは、どこから読めばいいか分からず学習が止まりがちです。このスキルは「アーキテクチャの入口 → 中核概念 → 難所 → 応用」という順序で、粒度の揃った学習単位に切り分けることで、その停滞を防ぎます。

## 前提

- `gh` CLI が認証済みであること (`gh auth status` で確認)。
- Issue の登録先は既定で `shimamatz/notes`。ユーザーが別リポジトリを指定したらそちらを優先する。
- ノートリポジトリの規約 (`AGENTS.md`): タイトルが `質問:` で始まる、または `article-request` ラベルが付いた open Issue が記事化対象。したがって Issue のタイトルは必ず `質問:` で始め、`article-request` ラベルを付ける。
- このスキルの責務は **Issue 登録まで**。記事本体の生成 (Astro ノート・3 枚の editorial 図解 PNG・commit/push・Issue クローズ) はノートリポジトリの既存フローの担当。仕様が変わりやすいので、記事化まで求められたら着手前に最新の `AGENTS.md` を読むこと。

## ワークフロー

### 1. 対象を取り込む

- GitHub URL なら浅くクローンする: `gh repo clone <owner>/<repo> -- --depth 1`。ローカルパスならそのまま使う。
- まず全体像を掴む。README、`docs/`、トップレベルのディレクトリ構成、各サブパッケージの役割、主要な言語・依存関係を読む。
- README の「特徴」「アーキテクチャ」「技術解説」節は議題の宝庫。図 (mermaid など) があれば、そこが説明の核になる。

### 2. 学習議題を抽出する

コードベースを、粒度の揃った独立した学習単位に切り分ける。良い議題は「1 記事で読み切れる 1 つの問い」になっている。以下の観点で漏れなく洗い出すと、初心者が段階的に理解できる並びになる:

- **全体像・存在意義** — 「これは何を解決するライブラリ/アプリか」「従来手法とどう違うか」。最初の 1 本はここ。
- **アーキテクチャ** — コンポーネント分割、データや制御の流れ、境界 (プロセス境界・FFI 境界・言語境界)。
- **中核メカニズム** — その技術を成立させている鍵となる仕組み。1 つの仕組み = 1 議題。
- **難所・落とし穴** — 安全性やライフサイクル管理、リソース解放、並行性、エラー処理など、実装者が注意を払っている箇所。コメントで注意書き (`NOTE:` / `TODO:` / 「〜してはならない」) がある所は良い議題になる。
- **ツールチェーン・ビルド** — クロスビルド、コード生成、バインディング生成など、ユーザーのスタックから遠い部分ほど価値が高い。
- **API・使い方** — 利用者視点のインターフェイスと典型的な利用パターン。

ユーザーのスタックから遠い要素を優先する。既知の技術は議題化しても学びが薄い。5〜10 件を目安に、多すぎる場合は基礎から応用への依存順に並べて絞る。

### 3. Issue の下書きを作る

各議題を 1 Issue にする。本文をファイルに書き出してから `--body-file` で渡すと、シェルのクォートずれや配列インデックスずれ (zsh の配列は 1 始まりである点に注意) を避けやすい。

- **タイトル**: `質問: <その議題を初心者が発する問いの形>`。例: `質問: FFIの「関数ポインタ交換」とは何か、なぜ速いのか`。
- **本文**は次の型を守る。`AGENTS.md` が本文に「トピック・望む深さ・参照リンク」を期待しているため。

```markdown
## 背景
なぜこの議題を学ぶのか。リポジトリのどこ (ファイル/機能) に対応するか。

## 記事化してほしいこと
初心者に向けて説明してほしい点を箇条書き。前提知識も明示する。

## 望む深さ
初心者向け / 図解つき / コード例つき など。

## 参照
- <リポジトリ内の該当ファイルへのパスや permalink>
- <一次情報の URL>
```

### 4. 登録する

- 必要なら先にラベルを用意する: `gh label create article-request` (既存ならスキップ)。
- 登録前に既存 Issue と重複していないか確認する: `gh issue list -R shimamatz/notes --state all`。
- 各 Issue を登録する:

```sh
gh issue create -R shimamatz/notes \
  --title "質問: ..." \
  --body-file <draft.md> \
  --label article-request
```

- 登録後、作成された Issue 番号と URL を一覧でユーザーに報告する。**タイトルと本文がずれていないか必ず 1 件目を目視確認する** (バッチ登録はずれやすい)。

## 記事生成へ引き継ぐ

Issue 登録はここまで。記事化はノートリポジトリの既存フロー (`AGENTS.md` / `EDITORIAL_POLICY.md`) の担当で、Astro サイトとして公開される。技術ノートの現行仕様は「本文に `[図解1]`〜`[図解3]` を置き、`templates/editorial-image-generation-prompt.md` で 3 枚の editorial 図解 PNG (`<slug>-figure-1.png` 等) を生成して差し込む」もので、旧来の概念 SVG は残さない。**画像生成の工程を伴うため、記事化はこの環境だけで完結しないことがある** — その場合はユーザーに引き継ぎ方法を確認する。

## 心構え

議題の質がノートの質を決める。「キーワードの羅列」ではなく「読んだら 1 つ賢くなる問い」を立てること。そして、そのリポジトリが特別に工夫している所 — README で強調している点、コード中の注意コメント、わざわざ選ばれている依存 — に議題を寄せると、既存の入門記事の焼き直しではない学習ノートになる。
