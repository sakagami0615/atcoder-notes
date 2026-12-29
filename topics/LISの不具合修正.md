---
title: LISの不具合修正
created: 2026-02-21 22:54:09
updated: 2026-02-22 02:37:37
tags:
  - 技術
  - AtCoder
keywords:
  - LIS
  - ライブラリ
---

# LISの不具合修正

## 概要
LISの復元処理に不具合があったため修正する。
(参考リンクにあるコードは問題なく出力できているはずなので置き換えたい)

## 内容
下記のコードに修正。
⇒テストコードを追加して、動作確認済み
```python
# lib:begin
# [snippet_key] lib_lis
# [snippet_prefix] lib:lis
# [description] 最長増加部分列 (LIS: Longest Increasing Subsequence) を求める
import bisect

def LIS(n: int, a_list: list[int], inf: int = 2 ** 64 - 1) -> list[int]:
    dp = [inf] * n
    idx_list = [-inf] * n
    max_idx = -inf
    
    for i, a in enumerate(a_list):
        ind = bisect.bisect_left(dp, a)
        dp[ind] = a
        idx_list[i] = ind
        max_idx = max(max_idx, ind)

    # 復元(max_idxは0-indexed)
    # 後ろから見ていき、最初に出てくるmax_idxを採用する
    lis = [0] * (max_idx + 1)
    target_idx = max_idx
    for i in range(n - 1, -1, -1):
        if idx_list[i] == target_idx:
            lis[target_idx] = a_list[i]
            target_idx -= 1

    return lis

# lib:end
```


## 参考リンク
- LISの復元 (辞書順の最小となるLISを求める)
	- https://qiita.com/recuraki/items/9ba63b343660da2437e8#%E5%AE%9F%E8%A3%85%E4%BE%8B


## 内部リンク
[[abc446]]
