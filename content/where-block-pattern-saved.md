---
title: ブロックエディタで作成したブロックパターンはどこに保存されているか？
description: wp_blockという投稿タイプで、データベースのpostsテーブルに保存されています。メニューをカスタマイズすることで、編集も可能な一覧画面がいつでも呼び出せます。投稿タイプの登録処理をフィルターしてブロックパターンの挙動をカスタマイズすることもできます。
upDate: 2026-09-08
pubDate: 2026-09-08
author: （執筆者名）
image:
  url: /assets/posts/card-thumbnail.svg
  alt: 画像の説明
tags:
  - WordPress
status: draft
---

## 回答

ブロックエディタで保存したパターンは `wp_block`という投稿タイプで、データベースの`posts`テーブルに保存されています。`/wp-admin/edit.php?post_type=wp_block` にアクセスすると通常の投稿のような一覧が表示されます。投稿タイプの登録関数をフィルターして挙動をカスタマイズすることもできます。

## 解説
パターンのデータ自体は、データベースの`posts`テーブルに他の投稿と共に保存されます。投稿タイプは`wp_block`です。

しかし、一覧表示や編集はダッシュボードのサイドメニュー、外観 → エディター → パターンと、管理画面のメニュー階層としてはやや深いページになります。

そこで、`/wp-admin/edit.php?post_type=wp_block` にアクセスすると通常の投稿のような一覧でも表示できます。  

以下のようなフィルターを追加することで、一覧へのリンクをメニューに表示できます。外観の編集権限がないユーザーでも一覧で確認できるようになります。

```
// メニューに「パターン」を表示.
add_action(
	'admin_menu',
	function () {
		add_menu_page(
			'パターン',
			'パターン',
			'read',
			'edit.php?post_type=wp_block',
			'',
			'dashicons-block-default',
			50
		);
	}
);
```

投稿タイプの一つなので[register_{$post_type}_post_type_args](https://developer.wordpress.org/reference/hooks/register_post_type_post_type_args/)フィルターでカスタマイズができます。  
例えば、以下のようにすることで管理者のみがパターンを編集でき、それ以外のユーザーは投稿に挿入できるのみとする、というような細やかな制御ができます。 

```
/**
 * ブロックパターンの編集権限を管理者に限定する。
 */
add_filter(
	'register_wp_block_post_type_args',
	function ( $args ) {

		// パターンの編集に必要な権限。
		$edit_cap = 'manage_options';

		$args['capabilities'] = array_merge(
			$args['capabilities'] ?? array(),
			array(
				// 閲覧。
				'read'                   => 'read',
				'read_posts'             => 'read_posts',

				// 作成・編集。
				'edit_posts'             => $edit_cap,
				'edit_others_posts'      => $edit_cap,
				'edit_private_posts'     => $edit_cap,
				'edit_published_posts'   => $edit_cap,
				'create_posts'           => $edit_cap,
				'publish_posts'          => $edit_cap,

				// 削除。
				'delete_posts'           => $edit_cap,
				'delete_others_posts'    => $edit_cap,
				'delete_private_posts'   => $edit_cap,
				'delete_published_posts' => $edit_cap,
			)
		);

		return $args;
	},
	99,
	2
);
```

投稿なのでパターンにカスタムフィールドを付与することもできます。
