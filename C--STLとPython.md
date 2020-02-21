| C++STL | Python | (Pythonの)参考|
|--|--|--|
| abs |abs() |絶対値を返す 標準 |
| sin/cos/tan | math.sin/cos/tan(mat.degrees/radians()) | 基本はラジアン https://note.nkmk.me/python-math-sin-cos-tan/ |
| string | str() |標準|
| min/max | max/min |標準|
| swap | a,b = b, a| とかでもよい|
| __gcd | |
| rand | |
| clock | |
| reverse | |
| sort | sorted()/ obj.sort() | .sortは破壊的なソート,sorted非破壊的なソートデフォルトで昇順, reverse=Trueで降順,key=でキー指定可 https://note.nkmk.me/python-list-sort-sorted/|
| vector | 配列 | 標準で可変長配列 |
| stack/queue | lsit/from collections import deque | 簡単なものならlistでできる.pop(),popleft(),append() キューはdequeが高速.(listはpopのたびに全体をシフトさせるのて遅い)
| priority_queue | |
| map | |
| lower_bound | |
| set | |
| pair | |
| tuple | |
| assert | |
| count | |
| find | |
| next_permutation | |
| __builtin_popcount | |
| bitset | |