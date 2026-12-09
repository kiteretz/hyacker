---
title: JavaScript でビューポート幅に応じて処理を分けるには？
description: window.matchMedia() と matches プロパティを使って、CSS のメディアクエリと同じ条件で JavaScript の処理を分岐する方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
status: publish
---

## 回答

`window.matchMedia()` にメディアクエリ文字列を渡し、返ってきたオブジェクトの `matches` プロパティで判定する。

```js
if (window.matchMedia('(min-width: 1024px)').matches) {
  console.log('This is wide screen');
} else {
  console.log('This is narrow screen');
}
```

## 解説

### `matchMedia()` の仕組み

`window.matchMedia()` は、CSS の `@media` で書くのと同じ条件文字列を受け取り、`MediaQueryList` というオブジェクトを返す。

```js
const mediaQueryList = window.matchMedia('(min-width: 1024px)');

mediaQueryList.matches; // 条件に合致していれば true、そうでなければ false
mediaQueryList.media; // '(min-width: 1024px)'
```

`matches` が `true` なら、その時点でメディアクエリの条件に合致しているということ。

### `window.innerWidth` との違い

`window.innerWidth` を使って `if (window.innerWidth >= 1024)` のように書くこともできるが、`matchMedia()` には次のようなメリットがある。

- CSS のメディアクエリと同じ書き方ができるため、CSS 側のブレイクポイントと条件をそろえやすい
- 幅以外の条件（向き、ホバーの可否、ダークモードなど）も同じ方法で判定できる

### 幅以外の条件で分岐する

メディアクエリとして書ける条件であれば、何でも判定できる。

```js
// 横向き（ランドスケープ）かどうか
window.matchMedia('(orientation: landscape)').matches;

// ダークモードかどうか
window.matchMedia('(prefers-color-scheme: dark)').matches;

// アニメーションを減らす設定（macOS の「視差効果を減らす」など）がされているかどうか
window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```

### 判定は実行した瞬間の状態

`matches` は「コードを実行した瞬間」の状態を返すだけなので、その後にウィンドウをリサイズしても自動で再判定はされない。\
リサイズに合わせて処理を切り替えたい場合は、`change` イベントを使う。詳しくは [JavaScript でメディアクエリの状態変化を検知するには？](/post/js-detect-media-query-status-change/) を参照。

## 参考

- [Window: matchMedia() メソッド - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/Window/matchMedia)
- [MediaQueryList: matches プロパティ - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/MediaQueryList/matches)
