---
title: Dockerを用いたAtCoder環境構築
created: 2026-02-14 20:20:53
updated: 2026-03-06 01:47:04
tags:
  - 技術
  - AtCoder
keywords:
  - 環境構築
  - Docker
  - WSL
---

# Dockerを用いたAtCoder環境構築

## 概要
Windows環境でAtCoder環境を用意していたが、C言語環境（MinGW）が面倒だたため、WSL2環境に引っ越す。
ついでにDocker環境で作成できるようにする。

## 内容

### Windows側のAtCoder環境フォルダをそのままWSL2で使用（廃案）
WSL2ではデフォルトでWindows側のフォルダがマウントされる(/mntフォルダにマウントされるはず)ため、そのフォルダにアクセスして使用する。
Docker資材は新たに作成する。
⇒調子が悪くなったため、マウントフォルダを使用する案はやめた（Dropbox同期していたが、それもあまりよくなさそうだったし）

### AtCoderの資材をリポジトリにし、各環境でクローンして使用
AtCoderの資材としては以下の2つがあり、これらを各々のリポジトリで管理するようにした。
- atcoder-environmentリポジトリ
	- AtCoderのコンテスト or Upsolve用の環境資材
	- 特に見せられないコードなどもないのでGitHubのPublicで管理している
	- https://github.com/sakagami0615/atcoder-environment.git
- atcoder-my-libraryリポジトリ
	- AtCoder用に自作したライブラリコード
	- 他サイトから流用したコードなどもあるので、念のためBitBucketのPriveteで管理している

WSL2では下記リポジトリをクローンし、使用している。  
⇒もちろん両方ともDocker環境で使用する。  
⇒下記はコンテナ起動後の`docker ps`したもの。イメージが**atcoder**と**atcoder-library**と別れているが、テスト用のパッケージ(pytest等)があるかどうかの違いぐらい。  
```
b092cfaa0583   atcoder           "bash"      2 days ago     Exited (255) 2 days ago              atcoder-contest
7b454bb15505   atcoder-library   "bash"      10 days ago    Exited (255) 7 days ago              atcoder-my-library
```

⇒WSL2の調子が悪い以外には問題なさそうなので、本タスクはクローズする。

## 参考リンク



## 内部リンク
[[AtCoder環境をDropboxから引っ越す]]

