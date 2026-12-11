---
title: Node.js の ES modules で __dirname や __filename を使うには？
description: ES modules では使えない __dirname と __filename の代わりに、import.meta.dirname や import.meta.url を使ってファイルのパスを取得する方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
  - Node.js
status: publish
---

## 回答

`import.meta.dirname` と `import.meta.filename` を使う（Node.js v20.11.0 以降）。

```js
const __dirname = import.meta.dirname;
const __filename = import.meta.filename;
```

## 解説

### `__dirname` と `__filename` とは

Node.js の CommonJS（`require()` を使う書き方）では、次の 2 つの変数が最初から使える。

| 変数         | 内容                                     | 例                             |
| ------------ | ---------------------------------------- | ------------------------------ |
| `__filename` | 実行中のファイルの絶対パス               | `/Users/me/project/src/app.js` |
| `__dirname`  | 実行中のファイルがあるディレクトリのパス | `/Users/me/project/src`        |

しかし、ES modules（`import` / `export` を使う書き方）では、これらの変数は定義されていない。\
`package.json` に `"type": "module"` を指定したプロジェクトや、`.mjs` ファイルでそのまま使うと `ReferenceError: __dirname is not defined` というエラーになる。

### 古い Node.js の場合

`import.meta.dirname` と `import.meta.filename` は v20.11.0 から使える（v21 系は v21.2.0 から）。現在サポートされているバージョンならすべて使えるが、それより古い Node.js では `import.meta.url` からパスを組み立てる。

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

1. `import.meta.url` は、そのファイルの場所を `file:///Users/me/project/src/app.js` のような URL 形式で表す
2. `fileURLToPath()` で、URL 形式を通常のファイルパス（`/Users/me/project/src/app.js`）に変換する
3. `path.dirname()` で、ファイルパスからディレクトリ部分（`/Users/me/project/src`）を取り出す

使っている Node.js のバージョンは、ターミナルで `node -v` を実行すると確認できる。

### 使いどころ

ファイルを読み込むとき、`'./data.json'` のような相対パスは「スクリプトを実行したディレクトリ」が基準になる。\
そのため、実行する場所によってはファイルが見つからなくなる。

`__dirname` を使えば「スクリプトファイルがある場所」を基準にできるため、どこから実行しても同じファイルを読み込める。

```js
import fs from 'node:fs';
import path from 'node:path';

const filePath = path.join(import.meta.dirname, 'data.json');
const data = fs.readFileSync(filePath, 'utf-8');
```

ファイルを読み込むだけなら、`import.meta.url` を基準にした URL を `fs` に直接渡す方法もある。パスへの変換が不要になる。

```js
import fs from 'node:fs';

const data = fs.readFileSync(new URL('./data.json', import.meta.url), 'utf-8');
```

## 参考

- [Modules: ECMAScript modules | Node.js Documentation](https://nodejs.org/api/esm.html#importmetadirname)
- [Mimicking __dirname and __filename in ESM modules in Node.js - Human Who Codes](https://humanwhocodes.com/snippets/2023/01/mimicking-dirname-filename-nodejs-esm/)
