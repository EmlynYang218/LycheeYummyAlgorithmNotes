# 题目 去A还是去B

#### 题目描述

银河公司在北京有 n 位员工（n 为偶数），有 A、B 两个分部。对于所有的 i，1 ≤ i ≤ n，已知第 i 位员工的居住地到 A 的路程 A[i] 和到 B 的路程 B[i]。现需将一半的员工分配到 A 去上班，另一半员工分配到 B 去上班。问哪些员工去 A，哪些员工去 B，能使所有员工的上班路程之和最短？

#### 关于输入

第一行为一个偶数 n，代表员工总数，满足 2 ≤ n ≤ 100000。
接下来 n 行，这 n 行中的第 i 行代表第 i 位员工的居住地到 A、B 的路程，为两个整数 A[i]、B[i]，满足 1 ≤ A[i] ≤ 1000，1 ≤ B[i] ≤ 1000。

#### 关于输出

一个整数，为最优分配方案下，所有员工的上班路程之和。

#### 例子输入

```
4
273 323
541 661
76 792
958 676
```

#### 例子输出

```
1616
```

```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int MAX_LEN = 100004;

struct worker {
  int da, db, diff;
};

bool cmp(const worker& a, const worker& b){
  return a.diff > b.diff;
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);

  int n;
  cin >> n;

  vector<worker> list;

  long long res=0;

  for (int i = 0; i < n; i++) {
    worker w;
    cin >> w.da >> w.db;
    w.diff = abs(w.da - w.db);
    list.push_back(w);
  }

  // 数据量大，考虑贪心
  // 定义abs(A[i]-B[i])为第i位员工的“损失”，按照损失从大到小排序，先让损失大的去更短的路。
  sort(list.begin(), list.end(), cmp);

  int cnt_a = 0;
  int cnt_b = 0;

  for (int i = 0; i < n; i++) {
    if ((cnt_a < n / 2) && (cnt_b < n / 2)) {
      if (list[i].da < list[i].db) {
        res += list[i].da;
        cnt_a++;
      } else {
        res += list[i].db;
        cnt_b++;
      }
    }else if(cnt_a < n / 2){
        res += list[i].da;
        cnt_a++;
    }else{
        res += list[i].db;
        cnt_b++;
    }
  }

  cout<<res;

  return 0;
}
```