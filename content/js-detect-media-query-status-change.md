---
title: JavaScript でメディアクエリの状態変化を検知するには？
description: matchMedia() で取得した MediaQueryList の change イベントを使い、ブレイクポイントをまたいだタイミングで処理を切り替える方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
  - "Editor's Picks"
status: publish
---

## 回答

`window.matchMedia()` で作成した `MediaQueryList` の `change` イベントを `addEventListener()` で監視する。

```js
const mediaQueryList = window.matchMedia('(min-width: 1024px)');

mediaQueryList.addEventListener('change', (event) => {
  if (event.matches) {
    console.log('This is wide screen');
  } else {
    console.log('This is narrow screen');
  }
});
```

## 解説

### `change` イベントが発生するタイミング

`change` イベントは、メディアクエリの判定結果が切り替わったときにだけ発生する。\
上の例では、ビューポート幅が `1024px` をまたいだ瞬間にだけ処理が実行される。

イベントオブジェクトの `matches` プロパティには、切り替わった後の状態（条件に合致しているかどうか）が入っている。

### `resize` イベントとの違い

`window` の `resize` イベントでも同じようなことはできるが、`resize` はウィンドウサイズが 1px 変わるたびに何度も発生する。

```js
// resize の場合：リサイズ中ずっと実行される
window.addEventListener('resize', () => {
  if (window.innerWidth >= 1024) {
    // ...
  }
});
```

ブレイクポイントをまたいだときだけ処理したい場合は、`change` イベントを使う方が無駄な処理が発生せず効率的。

### ページ読み込み時の状態にも対応する

`change` イベントは「状態が変わったとき」にしか発生しないため、ページを開いた時点の状態では処理が実行されない。\
読み込み時にも同じ処理を行いたい場合は、処理を関数にまとめて最初に 1 回呼び出しておく。

```js
const mediaQueryList = window.matchMedia('(min-width: 1024px)');

const handleChange = (matches) => {
  if (matches) {
    console.log('This is wide screen');
  } else {
    console.log('This is narrow screen');
  }
};

// 読み込み時に 1 回実行
handleChange(mediaQueryList.matches);

// 状態が変わるたびに実行
mediaQueryList.addEventListener('change', (event) => handleChange(event.matches));
```

### 使いどころ

- PC ではホバーで開き、スマホではタップで開くメニューの切り替え
- スマホ幅のときだけスライダーを有効にする
- ブレイクポイントごとに異なるアニメーションを設定する

一度だけ判定すればよい場合は、[JavaScript でビューポート幅に応じて処理を分けるには？](/post/js-matchmedia-matches/) の方法で十分。

## 参考

- [MediaQueryList - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/MediaQueryList)
- [Window: matchMedia() メソッド - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/Window/matchMedia)
