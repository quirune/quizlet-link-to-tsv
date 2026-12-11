# Quizlet → TSV

**A client-side bookmarklet for exporting Quizlet flashcards to TSV.**

[Install bookmarklet](https://quirune.github.io/quizlet-link-to-tsv/) · [日本語](#日本語)

## Overview

Convert terms and definitions from a Quizlet study set already open in your browser into a portable tab-separated file, without a separate conversion server.

## Motivation

I simply wanted a lightweight tool that could turn a Quizlet study set into a TSV file without a complicated workflow. The bookmarklet is designed around that single task, keeping installation and conversion as simple as possible.

## Features

- Bookmarklet installation on desktop browsers and Safari on iPhone/iPad.
- Extract terms and definitions from page-embedded JSON.
- UTF-8 TSV with BOM, with terms in the first column and definitions in the second.
- Filename derived from the study set title.
- Conversion performed locally in the browser.

## Usage

### Desktop

1. Open the installation page.
2. Drag the Quizlet → TSV button to the bookmarks bar.
3. Open an accessible Quizlet study set and click the saved bookmarklet.

### iPhone / iPad (Safari)

1. Copy the code on the installation page.
2. Add the page to your bookmarks using Share.
3. Edit the bookmark, name it Quizlet → TSV, and replace its URL with the copied code.
4. Open the study set and tap the bookmark.

## Implementation

Plain HTML, CSS and JavaScript. The bookmarklet reads embedded JSON from the current page, extracts card sides, normalizes tabs and line breaks, and creates a downloadable Blob. GitHub Pages serves the installation page. The legacy Vercel API files are retained but are not needed for the bookmarklet.

## Development

No build step is required for the installation page. Serve `index.html` using a static HTTP server. GitHub Pages can publish the root of the main branch.

## Limitations

Only use study sets you are authorized to access and export. The tool does not bypass access restrictions. Quizlet page changes or browser restrictions may prevent extraction or download. Live-site and iOS-device verification of the bookmarklet is not documented.

---

## 日本語

**Quizletの学習セットを、ブックマークレットでTSVに変換するツール。**

[登録ページを開く](https://quirune.github.io/quizlet-link-to-tsv/)

### 開発のきっかけ

Quizletの学習セットを手軽にTSVへ変換できるシンプルなツールが欲しかったため制作しました。機能を絞り、ブックマークレットで変換できるようにしています。

### 使い方

PCでは登録ボタンをブックマークバーにドラッグします。iPhone・iPadではSafariでコードをコピーし、登録ページのブックマークのURLをそのコードに置き換えます。以降、Quizletの教材を開いた状態で登録したブックマークを押します。

### 技術・仕様

HTML・CSS・JavaScriptのみで構成。ページ内JSONから用語と定義を抽出し、UTF-8（BOM付き）の2列TSVをブラウザ内で生成します。外部変換APIは不要です。

### 制限

閲覧・書き出しが許可された教材のみを対象とし、アクセス制限の回避は行いません。ページ構造やブラウザによっては動作しない場合があります。実サイト・iOS実機での検証結果は未掲載です。

## License & Attribution

This is an independent tool, not affiliated with Quizlet. Respect the rights of study-set authors and Quizlet's terms. No open-source license has been selected.
