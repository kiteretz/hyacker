---
title: フックはどう探せばいいか？
description: WordPressのアクションフックやフィルターフックは名前が分かっていれば公式リファレンスのDeveloper Resourcesで探せます。QueryMonitorなど開発用プラグインでフックを表示できるものもあります。あるいはプラグインやテーマ内部にもフックが用意されていることがあります、プラグインの開発元のサイトをみてみましょう。
upDate: 2026-12-21
pubDate: 2026-12-21
author: Akiya
image:
  url: /assets/posts/card-thumbnail.svg
  alt: 
tags:
  - WordPress
status: draft
---

## 回答

アクションやフィルターの名前が分かっていれば公式リファレンスの[Developer Resources](https://developer.wordpress.org/)で検索できます。また、関数リファレンスのhooksという項目には、その関数内部のフックがリストアップされています。QueryMonitorなど開発用プラグインでフックを表示できるものもあります。あるいはプラグインやテーマ内部にもフックが用意されていることがあります、プラグインの開発元のサイトをみてみましょう。最終手段はPHPコードを直接調べることです。

## 解説

### WordPressのリファレンスで探す

WordPress 公式の開発者向けリファレンスにまとめられています。  
[Hooks – Common APIs Handbook | Developer.WordPress.org](https://developer.wordpress.org/apis/hooks/)


フック名が分かっていれば、検索フォームからも探せます。  
[Hooks | Developer.WordPress.org](https://developer.wordpress.org/reference/hooks/)



また関数リファレンスには`hooks`という項目があります。
例えば[get_permalink](https://developer.wordpress.org/reference/functions/get_permalink/#hooks)関数の`hooks`を見ると、内部に3つのフィルターがあることが分かります。

![](2026/11/search-hooks-fig-1.png)

### 開発用プラグインを使う

開発用のプラグインには、フックを検出できるものがあります。

例えば[Query Monitor](https://ja.wordpress.org/plugins/query-monitor/)プラグインでは、表示中のページについてフックの一覧と、フックごとに読み込まれている関数を確認することができます。

![](2026/11/search-hooks-fig-2.png)

![](2026/11/search-hooks-fig-3.png)


### プラグインに用意されたフックを探す

プラグイン開発元の公式ドキュメントに記載があるかもしれません。

例えばACFには、フックのリファレンスがあります。  
[ACF | Resources, Documentation, API, How to &amp; Tutorial Articles](https://www.advancedcustomfields.com/resources/#actions)

Yoast Duplicate Postの開発者向けページには[Filters and actions](https://developer.yoast.com/duplicate-post/filters-actions/)というリファレンスが用意されています。
