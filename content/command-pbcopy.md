---
title: コマンドの結果をクリップボードにコピーするには？（macOS）
description: macOS の pbcopy コマンドを使い、ファイルの内容やコマンドの実行結果をターミナルから直接クリップボードにコピーする方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - Terminal
status: publish
---

## 回答

`pbcopy` コマンドに、パイプ（`|`）やリダイレクト（`<`）で内容を渡す。

```bash
# コマンドの結果をコピー
ls | pbcopy

# ファイルの内容をコピー
pbcopy < sample.txt
```

## 解説

### `pbcopy` とは

`pbcopy` は、受け取ったテキストをクリップボードにコピーする macOS のコマンド。\
ターミナルの出力をマウスで選択してコピーする手間が省け、長い出力でも取りこぼしなくコピーできる。

### パイプとリダイレクト

`pbcopy` は「標準入力」からテキストを受け取るため、パイプかリダイレクトを使って内容を渡す。

- **パイプ（`|`）**：左のコマンドの実行結果を、右のコマンドに渡す
- **リダイレクト（`<`）**：ファイルの内容を、コマンドに渡す

次の 2 つは、どちらも `sample.txt` の内容をコピーする。

```bash
pbcopy < sample.txt
cat sample.txt | pbcopy
```

### 使用例

```bash
# カレントディレクトリ以下の PNG ファイルの一覧をコピー
find . -name "*.png" | pbcopy

# package.json から "version" を含む行だけをコピー
grep 'version' package.json | pbcopy

# 現在のディレクトリのパスをコピー
pwd | pbcopy

# SSH の公開鍵をコピー（サーバーや GitHub に登録するとき）
pbcopy < ~/.ssh/id_ed25519.pub
```

```bash
pwd | tr -d '\n' | pbcopy
```

### クリップボードの内容を出力する `pbpaste`

反対に、クリップボードの内容を出力するには `pbpaste` コマンドを使う。

```bash
# クリップボードの内容をターミナルに表示
pbpaste

# クリップボードの内容をファイルに保存
pbpaste > memo.txt
```

## 参考

- pbcopy(1) manpage（ターミナルで `man pbcopy` を実行して確認）
