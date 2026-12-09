---
title: JavaScript でタッチデバイスかどうかを判定するには？
description: window.matchMedia() と hover メディア特性を使って、タッチデバイス（ホバーできない端末）かどうかを判定する方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
status: publish
---

## 回答

`window.matchMedia()` に `'(hover: none)'` を渡し、`matches` プロパティで判定する。

```js
if (window.matchMedia('(hover: none)').matches) {
  console.log('this is a touch device');
} else {
  console.log('this is a mouse device');
}
```

## 解説

### `hover` メディア特性とは

`hover` は、メインの入力方法で「ホバー（要素の上にカーソルを乗せる操作）」ができるかどうかを表すメディア特性。

| 値      | 意味                             | 主な端末                    |
| ------- | -------------------------------- | --------------------------- |
| `hover` | ホバーできる                     | マウスやトラックパッドの PC |
| `none`  | ホバーできない（またはしにくい） | スマホ、タブレット          |

スマホやタブレットは指で操作するため、ホバーの状態がない。そのため `(hover: none)` に合致すれば、タッチ操作がメインの端末と判断できる。

### `pointer` メディア特性と組み合わせる

`pointer` は、メインの入力方法の「精度」を表すメディア特性。

- `fine`：マウスなど、細かい位置を指定できる
- `coarse`：指など、おおまかな位置しか指定できない

```js
// ホバーできず、かつ指で操作する端末
const isTouchDevice = window.matchMedia('(hover: none) and (pointer: coarse)').matches;
```

`hover` と組み合わせることで、より確実にタッチデバイスを判定できる。

### CSS でも同じ条件が使える

同じメディア特性は CSS でも使える。たとえば、ホバーできる端末でだけホバー時のスタイルを当てたい場合は次のように書く。

```css
@media (hover: hover) {
  .button:hover {
    opacity: 0.7;
  }
}
```

スマホでボタンをタップした後に、ホバーのスタイルが残ってしまう問題を防げる。

### タッチとマウスの両方に対応した端末について

タッチ対応のノート PC や、マウスをつないだタブレットのように、両方の入力方法を持つ端末もある。\
`hover` と `pointer` は「メインの入力方法」を判定するものなので、こうした端末ではどちらの結果になるかが端末によって異なる。判定結果だけで機能を完全に切り分けず、どちらの操作でも使えるようにしておくと安心。

操作ごとに処理を変えたい場合は、端末を判定するのではなく、Pointer Events の `pointerType` で「今の操作がタッチかマウスか」を見る方法が確実。

```js
button.addEventListener('pointerdown', (event) => {
  if (event.pointerType === 'touch') {
    console.log('タッチで操作された');
  } else if (event.pointerType === 'mouse') {
    console.log('マウスで操作された');
  }
});
```

`pointerType` には `'mouse'`・`'touch'`・`'pen'` のいずれかが入る。

## 参考

- [Window: matchMedia() メソッド - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/Window/matchMedia)
- [hover - CSS | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/@media/hover)
- [pointer - CSS | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/@media/pointer)
- [PointerEvent: pointerType プロパティ - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/PointerEvent/pointerType)
