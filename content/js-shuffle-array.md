---
title: JavaScript で配列をシャッフルするには？
description: JavaScript で配列をランダムに並び替える方法として、偏りのないアルゴリズム Fisher–Yates シャッフルの書き方と仕組みを解説
upDate: 2026-12-01
pubDate: 2026-12-01
author: Shogo
tags:
  - Editor's Picks
  - JavaScript
status: publish
---

## 回答

Fisher–Yates（フィッシャー–イェーツ）シャッフルというアルゴリズムを使う。\
元の配列を変更せず、シャッフルした新しい配列を返す場合は次のように書く。

```js
const shuffleArray = (array) => {
  const result = [...array];
  for (let i = result.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [result[i], result[j]] = [result[j], result[i]];
  }
  return result;
};

shuffleArray([1, 2, 3, 4, 5]); // 例: [3, 5, 1, 4, 2]
```

## 解説

### Fisher–Yates シャッフルの仕組み

配列の末尾から先頭に向かって、次の手順を繰り返す。

1. 現在の位置 `i` を決める（最初は最後の要素）
2. `0` 〜 `i` の中からランダムな位置 `j` を選ぶ
3. `i` 番目と `j` 番目の要素を入れ替える
4. `i` を 1 つ前に進めて、先頭に着くまで繰り返す

入れ替えが終わった末尾側の要素は「確定済み」となり、以降は残りの要素だけでくじ引きを続けるイメージ。\
これにより、すべての並び順が同じ確率で出現する（偏りがない）。

### コードの細かいポイント

- `[...array]` でコピーを作ってから並び替えているため、元の配列は変更されない
- `Math.random()` は `0` 以上 `1` 未満の値を返すので、`Math.floor(Math.random() * (i + 1))` で `0` 〜 `i` の整数が得られる
- `[result[i], result[j]] = [result[j], result[i]];` は分割代入を使った値の入れ替え。一時変数を用意せずに 2 つの値を交換できる

### 元の配列をそのまま並び替える場合

コピーが不要で、元の配列を直接書き換えてよい場合は次のように書ける。

```js
const shuffleArrayInPlace = (array) => {
  for (let i = array.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [array[i], array[j]] = [array[j], array[i]];
  }
};

const numbers = [1, 2, 3, 4, 5];
shuffleArrayInPlace(numbers);
console.log(numbers); // 例: [2, 4, 5, 1, 3]
```

ほかの処理でも同じ配列を参照している場合、意図せず順番が変わってしまう原因になるため、迷ったら新しい配列を返す方を使うとよい。

### 使いどころ

- クイズや問題の出題順をランダムにする
- スライダーやギャラリーの表示順をアクセスごとに変える
- 抽選・グループ分けなどの簡易的な処理

## 参考

- [Fisher–Yates shuffle - Wikipedia](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)
- [Math.random() - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
- [分割代入 - JavaScript | MDN](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
