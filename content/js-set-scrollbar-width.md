---
title: スクロールバーの幅を取得して CSS で使うには？
description: window.innerWidth と clientWidth の差からスクロールバーの幅を求め、ResizeObserver で CSS カスタムプロパティとして設定・更新する方法を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - JavaScript
  - CSS
status: publish
---

## 回答

`window.innerWidth` から `document.documentElement.clientWidth` を引いた値がスクロールバーの幅になる。\
それを CSS カスタムプロパティとして設定し、`ResizeObserver` で変化を監視する。

```js
const resizeObserver = new ResizeObserver(() => {
  document.documentElement.style.setProperty(
    '--scrollbar-width',
    `${window.innerWidth - document.documentElement.clientWidth}px`,
  );
});
resizeObserver.observe(document.documentElement);
```

## 解説

### なぜ差を取るとスクロールバーの幅になるのか

2 つの値は、どちらもビューポートの幅を表すが、スクロールバーを含むかどうかが異なる。

| 値                                     | スクロールバー |
| -------------------------------------- | -------------- |
| `window.innerWidth`                    | 含む           |
| `document.documentElement.clientWidth` | 含まない       |

そのため、`innerWidth - clientWidth` でスクロールバーの幅だけが残る。\
スクロールバーが表示されていない場合や、macOS のようにスクロールバーがコンテンツに重なって表示される環境では `0` になる。

### なぜ `ResizeObserver` で監視するのか

スクロールバーの有無や幅は、次のようなタイミングで変わる。

- ウィンドウをリサイズしたとき
- コンテンツが増減して、スクロールが必要かどうかが切り替わったとき
- ブラウザのズーム倍率を変えたとき

`ResizeObserver` で `<html>` 要素（`document.documentElement`）のサイズを監視しておけば、これらの変化に合わせて値を更新できる。なお、`ResizeObserver` は `observe()` した直後にも 1 回実行されるため、初期値も自動で設定される。

### CSS での使用例

`100vw` はスクロールバーの幅を含むため、`width: 100vw` を指定すると、スクロールバーの分だけ横にはみ出してしまう。取得した幅を使うと、スクロールバーを除いた画面幅いっぱいの要素を作れる。

```css
.full-width {
  width: calc(100vw - var(--scrollbar-width, 0px));
}
```

`var(--scrollbar-width, 0px)` の 2 つ目の値は、JavaScript が実行される前など、カスタムプロパティが未設定のときに使われる値。

### モーダルを開いたときのレイアウトずれは CSS だけで防げる

モーダルを開くときに `overflow: hidden` でスクロールを止めると、スクロールバーが消えた分だけレイアウトが横にずれることがある。このずれを防ぐだけなら、スクロールバーの幅を取得しなくても、CSS の `scrollbar-gutter` で対応できる。

```css
html {
  scrollbar-gutter: stable;
}
```

`scrollbar-gutter: stable` を指定すると、スクロールバーが表示されていないときも、その分の領域があらかじめ確保される。そのため、スクロールバーが消えてもレイアウトがずれない。

## 参考

- [Window: innerWidth プロパティ - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/Window/innerWidth)
- [Element: clientWidth プロパティ - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/Element/clientWidth)
- [ResizeObserver - Web API | MDN](https://developer.mozilla.org/ja/docs/Web/API/ResizeObserver)
- [scrollbar-gutter - CSS | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/scrollbar-gutter)
