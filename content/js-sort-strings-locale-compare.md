---
title: 大文字と小文字が混ざった文字列の配列を自然な順でソートするには？
description: sort() の比較関数に localeCompare() を使い、大文字・小文字が混ざった文字列や数字を含む文字列を自然な順番で並び替える方法を解説
upDate: 2026-12-09
pubDate: 2026-12-01
author: Shogo
tags:
  - JavaScript
status: publish
---

## 回答

`sort()` の比較関数で `localeCompare()` を使う。

```js
['apple', 'Banana', 'Apple', 'banana'].sort((a, b) => a.localeCompare(b));
// ['apple', 'Apple', 'banana', 'Banana']
```

## 解説

### `sort()` だけだと大文字が先に来てしまう

比較関数を渡さずに `sort()` を使うと、次のような結果になる。

```js
['apple', 'Banana', 'Apple', 'banana'].sort();
// ['Apple', 'Banana', 'apple', 'banana']
```

`sort()` は、デフォルトでは文字を UTF-16 の文字コードの値で比較する。\
文字コードでは大文字（`A` 〜 `Z`）が小文字（`a` 〜 `z`）より前にあるため、「大文字で始まるもの → 小文字で始まるもの」の順に並んでしまう。

### `localeCompare()` とは

`localeCompare()` は、2 つの文字列を言語の慣習に沿って比較し、その結果を数値で返すメソッド。

```js
'a'.localeCompare('b'); // 負の数（a が前）
'b'.localeCompare('a'); // 正の数（b が後）
'a'.localeCompare('a'); // 0（同じ）
'a'.localeCompare('A'); // 負の数（小文字が前）
'A'.localeCompare('a'); // 正の数（大文字が後）
```

この戻り値は `sort()` の比較関数が求める形式と同じなので、そのまま渡せる。\
辞書と同じように「アルファベット順に並べ、同じ単語なら小文字 → 大文字」の順で並ぶ。

### 数字を含む文字列を並び替える

ファイル名のように数字を含む文字列は、通常の比較だと `10` が `2` より前に来てしまう。

```js
['item10', 'item2', 'item1'].sort((a, b) => a.localeCompare(b));
// ['item1', 'item10', 'item2']
```

オプションで `numeric: true` を指定すると、数字部分を数値として比較できる。

```js
['item10', 'item2', 'item1'].sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));
// ['item1', 'item2', 'item10']
```

2 つ目の引数は比較に使う言語（ロケール）で、`undefined` にすると実行環境の言語設定が使われる。\
ブラウザや OS の言語設定によって並び順が変わる可能性があるため、どの環境でも同じ結果にしたい場合は `'ja'` や `'en'` のように明示しておく。

```js
a.localeCompare(b, 'ja', { numeric: true });
```

### 元の配列を変更したくない場合

`sort()` は元の配列を直接並び替える。元の配列を残したい場合は、新しい配列を返す `toSorted()` を使う。

```js
const fruits = ['apple', 'Banana', 'Apple', 'banana'];
const sorted = fruits.toSorted((a, b) => a.localeCompare(b));
// fruits は元の順番のまま
```

## 参考

- [Array.prototype.sort() - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Array.prototype.toSorted() - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)
- [String.prototype.localeCompare() - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
