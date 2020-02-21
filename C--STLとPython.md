| C++STL | Python | (Pythonの)参考|
|--|--|--|
| abs |abs() |絶対値を返す 標準 |
| sin/cos/tan | math.sin/cos/tan(mat.degrees/radians()) | 基本はラジアン https://note.nkmk.me/python-math-sin-cos-tan/ |
| string | str() |標準|
| min/max | max/min |標準|
| swap | a,b = b, a| とかでもよい|
| gcd | math.gcd(a,b) | Python3.5以前は fractions.gcd() |
| rand | random.random() random.randrange() random.randint() |https://note.nkmk.me/python-random-randrange-randint/|
| clock | time.time |　time.timie()の差分をとる|
| reverse | obj[::-1] reversed .reverse()|
| sort | sorted()/ obj.sort() | .sortは破壊的なソート,sorted非破壊的なソートデフォルトで昇順, reverse=Trueで降順,key=でキー指定可 https://note.nkmk.me/python-list-sort-sorted/|
| vector | 配列 | 標準で可変長配列 |
| stack/queue | lsit/from collections import deque | 簡単なものならlistでできる.pop(),popleft(),append() キューはdequeが高速.(listはpopのたびに全体をシフトさせるのて遅い)
| priority_queue | heapq | |
| map | dict | 標準 |
| lower_bound | |
| set | set | 標準 |
| pair | なし | tupleで可 |
| tuple | tuple | 標準 |
| assert | assert | 標準|
| count | obj.count() | 一括でしたいときは collections.Counter で キーに要素、値に出現回数になる most_common()で出現回数順に取得 https://note.nkmk.me/python-collections-counter/|
| find | obj.index() |全部は indices = [i for i, x in enumerate(my_list) if x == "whatever"]|
| next_permutation | なし | import itertools permutations combinations  product combinations_with_replacement  https://qiita.com/uni745e/items/9823ce5cd9c279a12d8a| 
| __builtin_popcount | bin(42)[2:].count('1') |整数 x を二進数で表したとき、1 であるようなビットの個数を返す関数 |
| bitset | bisect.bisect_left/right | insertはO(N) かかるhttps://qiita.com/7shi/items/41d262ca11ea16d85abc|