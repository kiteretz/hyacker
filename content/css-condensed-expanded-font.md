---
title: CSS で文字を長体・平体にするには？
description: scale プロパティと width を組み合わせて、文字を横方向に縮める（長体）・広げる（平体）方法と、レイアウトを崩さないためのポイントを解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - CSS
status: publish
---

## 回答

`scale` で横方向だけを伸縮し、伸縮した分だけ `width` を逆に調整する。

```css
/* 長体（横幅を 80% に縮める） */
.condensed {
  scale: 0.8 1;
  width: 125%;
  transform-origin: left;
}

/* 平体（横幅を 125% に広げる） */
.expanded {
  scale: 1.25 1;
  width: 80%;
  transform-origin: left;
}
```

## 解説

### `scale` で横方向だけを伸縮する

`scale` は、要素を拡大・縮小するプロパティ。`scale: 0.8 1` のように値を 2 つ指定すると、`横方向の倍率 縦方向の倍率` になる。

### なぜ `width` も調整するのか

`scale` は見た目だけを変えるプロパティなので、要素がレイアウト上で占める幅は変わらない。\
そのため、`scale: 0.8 1` だけを指定すると、テキストは縮むが、右側に 20% の余白ができてしまう。

そこで、縮めた分だけ要素の幅を広げておく。`0.8` 倍にするなら、`1 ÷ 0.8 = 1.25` で `width: 125%` にすると、縮めた後の見た目の幅がちょうど `100%`（0.8 × 125%）になり、文章が親要素の幅いっぱいに収まる。

| 長体・平体の割合 | `scale`  | `width`   |
| ---------------- | -------- | --------- |
| 90%              | `0.9 1`  | `111.11%` |
| 80%              | `0.8 1`  | `125%`    |
| 125%             | `1.25 1` | `80%`     |

### `transform-origin: left` を指定する理由

`scale` は、デフォルトでは要素の中心を基準に伸縮する。\
幅を変えた要素を中心基準で伸縮すると、見た目の位置が左右にずれてしまうため、`transform-origin: left` で左端を基準にしておく。

## 参考

- [scale - CSS | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/scale)
- [transform-origin - CSS | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/transform-origin)
