---
title: VoiceOver でウェブサイトの読み上げを確認するには？
description: macOS の VoiceOver を使って、ウェブサイトがスクリーンリーダーで正しく読み上げられるかを確認するための基本操作を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - Editor's Picks
  - A11y
status: publish
---

## 回答

<kbd>Command</kbd> + <kbd>F5</kbd> で VoiceOver をオンにし、VO キー（<kbd>Control</kbd> + <kbd>Option</kbd>）と矢印キーでページを読み進める。

| 操作                  | キー                                  |
| --------------------- | ------------------------------------- |
| VoiceOver のオン/オフ | <kbd>Command</kbd> + <kbd>F5</kbd>    |
| 次・前の要素を読む    | VO キー + <kbd>→</kbd> / <kbd>←</kbd> |
| ボタン・リンクを押す  | VO キー + <kbd>Space</kbd>            |

## 解説

### VoiceOver とは

VoiceOver は、macOS や iOS に標準搭載されているスクリーンリーダー（画面の内容を音声で読み上げる機能）。\
目の不自由な人などが、実際にこの機能を使ってウェブサイトを閲覧している。

コーディングしたページを VoiceOver で読み上げてみると、次のような問題に気づける。

- 画像に `alt` が設定されておらず、ファイル名が読み上げられる
- アイコンだけのボタンが、何のボタンか分からない
- 見た目の順番と、読み上げられる順番が違う

### 起動できない場合

MacBook などでは、ファンクションキーが明るさや音量の調整に割り当てられているため、<kbd>Command</kbd> + <kbd>F5</kbd> で起動しないことがある。その場合は <kbd>Command</kbd> + <kbd>fn</kbd> + <kbd>F5</kbd> を試す。

### VO キーとは

VoiceOver の操作で使う修飾キーのこと。デフォルトでは <kbd>Control</kbd> + <kbd>Option</kbd> の同時押し、または <kbd>Caps Lock</kbd> が VO キーとして使える。\
たとえば「VO キー + <kbd>→</kbd>」は、<kbd>Control</kbd> + <kbd>Option</kbd> + <kbd>→</kbd> を意味する。

### 確認するときのポイント

- **<kbd>Tab</kbd> キーでも確認する**：<kbd>Tab</kbd> キーでリンクやボタンなどの操作できる要素だけを順に移動できる。キーボードだけで操作できるかの確認にもなる。ただし Safari は初期設定だと <kbd>Tab</kbd> キーでリンクに移動しないため、<kbd>Option</kbd> + <kbd>Tab</kbd> を使うか、Safari の「設定 > 詳細」で「Tab キーを押したときに Web ページ上の各項目を強調表示」をオンにしておく
- **ローターで一覧を確認する**：VO キー + <kbd>U</kbd> でローターを開くと、ページ内の見出しやリンクの一覧を確認できる。<kbd>←</kbd> <kbd>→</kbd> で一覧の種類を切り替えられる。見出しの構造が正しいかを確認するのに便利

### 簡易的に確認したい場合

VoiceOver がオンの状態で、ウェブサイト上のテキストをダブルクリックすると、その部分を読み上げてくれる。 特定の箇所だけをさっと確認したいときに便利。

### 読み上げを止めたいとき

<kbd>Control</kbd> キーを押すと、読み上げを一時停止できる。VoiceOver を終了するときは、再度 <kbd>Command</kbd> + <kbd>F5</kbd> を押す。

## 参考

- [Mac で VoiceOver を使い始める - Apple サポート](https://support.apple.com/ja-jp/guide/voiceover/vo4be8816d70/mac)
- [Mac の VoiceOver でローターを使用する - Apple サポート](https://support.apple.com/ja-jp/guide/voiceover/mchlp2719/mac)
