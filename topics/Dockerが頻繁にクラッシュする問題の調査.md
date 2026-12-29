---
title: Dockerが頻繁にクラッシュする問題の調査
created: 2026-02-16 21:25:28
updated: 2026-02-20 21:26:28
tags:
  - 技術
  - AtCoder
  - ナレッジ
keywords:
  - Docker
  - 不具合調査
---

# Dockerが頻繁にクラッシュする問題の調査

## 概要
以下の問題が頻繁に起こるため、調査する
- WindowsのDockerDesktopが頻繁にクラッシュしてしまう
- AtCoderのDockerコンテナが重い

## 内容

### WindowsのDockerDesktopが頻繁にクラッシュしてしまう
#### 調査
ChatGPTに聞いた感じだと以下の理由な濃厚だと思われる
1. ストレージ不調（空き容量不足、NVMe/SSDドライバ、ファイルシステム）
	- Cドライブ空き不足（特にWSLの ext4.vhdx が肥大化）
	- BitLocker/ドライバ/省電力が絡むI/Oタイムアウト
	- docker-desktop-data のvhdxが肥大化・断片化・破損気味
2. ファイル共有の置き場所問題（Windows側のパスをマウントしてビルドしてる等）
	- C:\... を大量に bind mount して、そこで npm install や pip install をやるとI/Oが重くなりがち
	- それがトリガでWSLが不安定→Docker Desktop巻き込み、がよくあります
	- 対策の基本: プロジェクトは \\wsl$\{distro}\home\... 側に置く（WSL内部で完結）

“原因特定”で効く確認として以下の2点があったが、両方とも特定には至らなかった
1. イベントビューア → Windowsログ → アプリケーション  
	Docker Desktop.exe / com.docker.backend / wsl.exe のエラー

2. イベントビューア → Windowsログ → システム  
	Hyper-V / LxssManager / ディスク / ドライバ関連

#### 実施内容
##### WSLのアップデート
下記を実施して解決するかを様子見。
```powershell
wsl --update
```
⇒これだけだと再発してしまった

##### WSLのリソース割り当て設定
Windowsのユーザフォルダ内に`.wslconfig`を作成し、以下のように記載するとリソースを設定することができる。
```
[wsl2]  
memory=8GB  
processors=4  
swap=8GB  
localhostForwarding=true
```

- 各項目の意味
	- `memory` : WSL が使える上限（これが無いと暴走→回収→フリーズが起きやすい）
	- `processors` : 任意だが固定した方が安定することが多い
	- `swap` : これが無いと OOM 系フリーズ増える
	- `localhostForwarding` : Windows と WSL2 の間で localhost (127.0.0.1) を相互に到達可能にするかどうかの設定

作成後、以下の手順を実施
1. `wsl --shutdown` を実行  
2. WSL 再起動  
3. `free -h` を確認

⇒うまく設定できていそうなので様子見。
```
> free -h
               total        used        free      shared  buff/cache   available
Mem:           7.8Gi       533Mi       6.5Gi       3.5Mi       928Mi       7.2Gi
Swap:          8.0Gi          0B       8.0Gi
```

⇒頻度は減ったけど、たまにクラッシュする。頻度下がって困ることが減ったのでタスククローズする

### AtCoderのDockerコンテナが重い
- Windows側に置いているフォルダ（E://フォルダ)の資産をマウントしているのが原因っぽい
- Dropbox環境に置くのではなく、Git環境において各デバイスはクローンする形にするのがいいかもしれない。

## 参考リンク
- Windows のイベントビューアーを使って、何がいつ起きたか調べる
	- https://laboradian.com/find-out-event-using-event-viewer/


## 内部リンク
[[AtCoder環境をDropboxから引っ越す]]
