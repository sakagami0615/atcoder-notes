---
title: AtCoder環境をDropboxから引っ越す
created: 2026-02-17 17:54:41
updated: 2026-02-20 21:49:54
tags:
  - 技術
  - AtCoder
keywords:
  - 整理
---

# AtCoder環境をDropboxから引っ越す

## 概要
Dockerのクラッシュの原因がマウントフォルダにありそうなので、環境フォルダの配置場所をWSL環境に移行する。
リポジトリ自体は作成済みなので、WSLのどこかにクローンして、コンテナ起動するだけでよいはず。

## 内容
3つのリポジトリをWSL2の下記フォルダにクローンして、コンテナを再起動した。
```text
~/atcoder_ws
```
クローンしたフォルダ名をリネームするのはやめた。
その都合で、docker-compose.ymlのマウント設定にてフォルダパスを一部変更した。
⇒現状調子がよさそうに見える（ターミナルも速く動作する）。様子見て問題なければクローズする。
⇒起動したコンテナの調子はかなりいいので、クローズする。

## 参考リンク
- atcoder-environment
	- https://github.com/sakagami0615/atcoder-environment
- ac-library
	- https://github.com/atcoder/ac-library.git

## 内部リンク
[[Dockerが頻繁にクラッシュする問題の調査]]
[[Dockerを用いたAtCoder環境構築]]