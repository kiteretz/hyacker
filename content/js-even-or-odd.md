---
title: JavaScript で偶数か奇数かを判定するには？
description: 剰余演算子 % を使って数値が偶数か奇数かを判定する方法と、負の数を扱うときのポイントを解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
status: publish
---

## 回答

剰余演算子 `%` で 2 で割った余りを求め、`0` なら偶数、そうでなければ奇数と判定する。

```js
const evenOrOdd = (n) => (n % 2 === 0 ? 'even' : 'odd');

evenOrOdd(2); // 'even'
evenOrOdd(3); // 'odd'
```

## 解説

### 剰余演算子 `%` とは

`%` は、割り算の「余り」を返す演算子。

```js
7 % 3; // 1（7 ÷ 3 = 2 余り 1）
6 % 3; // 0（割り切れる）
```

正の整数を 2 で割った余りは `0` か `1` になるので、`n % 2` の結果で偶数か奇数かが分かる。

### `=== 1` ではなく `=== 0` で判定する理由

JavaScript の `%` は、割られる数が負の場合、余りも負になる。

```js
3 % 2; // 1
-3 % 2; // -1
```

そのため、「`n % 2 === 1` なら奇数」と書くと、負の奇数を正しく判定できない。\
`n % 2 === 0`（偶数かどうか）で判定すれば、正の数・負の数のどちらでも正しく動く。

### 真偽値を返す関数にする

条件分岐で使う場合は、`true` / `false` を返す関数にしておくと読みやすい。

```js
const isEven = (n) => n % 2 === 0;
const isOdd = (n) => n % 2 !== 0;

if (isEven(4)) {
  console.log('偶数');
}
```

### 使いどころ

- ループの中で、1 つおきに処理を変える
- 配列の要素を 1 つおきに取り出して、2 つのグループに振り分ける

```js
const items = ['a', 'b', 'c', 'd', 'e'];
const evenIndexItems = items.filter((_, index) => index % 2 === 0);
// ['a', 'c', 'e']
```

配列の index は `0` から始まるため、`index % 2 === 0` で取り出せるのは、人が数える順番では 1・3・5 番目の要素になる点に注意。

なお、リストの背景色を 1 行おきに変えるといった見た目だけの用途なら、JavaScript を使わずに CSS の `:nth-child(odd)` / `:nth-child(even)` で書ける。

## 参考

- [剰余 (%) - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Operators/Remainder)
