---
title: rsync でリモートサーバーのファイルをローカルに同期するには？
description: rsync コマンドを使ってリモートサーバーのファイルをローカルに同期する方法と、よく使うオプション、SSH のホストエイリアスの設定を解説
upDate: 2026-10-23
pubDate: 2026-10-23
author: Shogo
tags:
  - Editor's Picks
  - Terminal
status: publish
---

## 回答

`rsync [オプション] [コピー元] [コピー先]` の形で実行する。\
WordPress の `uploads` ディレクトリをリモートからローカルに同期する場合は次のようにする。

```bash
rsync -ahuvz hostalias:/example.com/public_html/wp-content/uploads/ wp-content/uploads/
```

`hostalias` は `~/.ssh/config` に設定したホストエイリアス。詳しくは、 [SSH のホストエイリアスを設定する](#ssh-のホストエイリアスを設定する) を参照。

## 解説

### rsync とは

`rsync` は、ローカルとリモートサーバーの間でファイルを転送・同期するコマンド。通信にはデフォルトで SSH が使われる。なお、コピー元とコピー先の両方をリモートにすることはできない。

### オプションの意味

例で使っている `-ahuvz` は、次のオプションをまとめて指定したもの。

| オプション | 正式名             | 内容                                                                         |
| ---------- | ------------------ | ---------------------------------------------------------------------------- |
| `-a`       | `--archive`        | ディレクトリを再帰的にコピーし、パーミッションや更新日時などの情報も保持する |
| `-h`       | `--human-readable` | ファイルサイズなどを読みやすい形式（`1.2M` など）で表示する                  |
| `-u`       | `--update`         | コピー先のファイルの方が新しい場合は上書きしない                             |
| `-v`       | `--verbose`        | 転送したファイルを表示する。`-vv` にするとスキップしたファイルも表示される   |
| `-z`       | `--compress`       | データを圧縮して転送する                                                     |

`-v` を付けないと何も表示されずに処理が進むため、付けておくと進み具合を確認しやすい。

### パスの末尾の `/` に注意する

コピー元のパスの末尾に `/` を付けるかどうかで、結果が変わる。

| コピー元               | 結果                                                               |
| ---------------------- | ------------------------------------------------------------------ |
| `.../uploads/`（あり） | `uploads` の**中身**がコピー先にコピーされる                       |
| `.../uploads`（なし）  | `uploads` **フォルダごと**コピーされる（`uploads/uploads` になる） |

ディレクトリの中身を同期したい場合は、コピー元の末尾に `/` を付ける。

### 実行前に結果を確認する

`-n`（`--dry-run`）を付けると、実際には転送せずに、転送されるファイルの一覧だけを確認できる。\
初めて実行するときや、パスが正しいか不安なときは、先に確認しておくと安心。

```bash
rsync -ahuvzn hostalias:/example.com/public_html/wp-content/uploads/ wp-content/uploads/
```

### コピー元で削除したファイルも反映する

rsync は、初期設定ではコピー元で削除したファイルをコピー先から削除しない。\
コピー先をコピー元と完全に同じ状態にしたい場合は `--delete` を付ける。

```bash
rsync -ahuvz --delete hostalias:/example.com/public_html/wp-content/uploads/ wp-content/uploads/
```

コピー先にしかないファイルはすべて削除されるため、必ず先に `-n` を付けて、削除されるファイルを確認してから実行する。

### SSH のホストエイリアスを設定する

`~/.ssh/config` に接続情報を書いておくと、冒頭のコマンド例のように `hostalias` といった短い名前で接続できるようになる。

```text
Host hostalias
  HostName     example.server.com
  Port         10022
  User         user
  IdentityFile ~/.ssh/id_ed25519
```

ホストエイリアスを設定していない場合は、次のコマンド例のように、鍵ファイルやポート番号を毎回指定する必要があるため、ホストエイリアスは設定しておくほうがよい。

```bash
rsync -ahuvz -e "ssh -i ~/.ssh/id_ed25519 -p 10022" user@example.server.com:/example.com/public_html/wp-content/uploads/ wp-content/uploads/
```

## 参考

- [rsync(1) manpage](https://download.samba.org/pub/rsync/rsync.1)
