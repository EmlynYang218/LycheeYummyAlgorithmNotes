#  POJ 3740 Easy Finding

#### 题目描述

给定N x M的0,1矩阵，求存在多少种方法选择若干行，使得每列有且只有一个1。其中N<=16,M<=300

#### 关于输入

输入以EOF为结束，包含多个测试点。
每个测试点的第一行是两个整数表示N,M
接下来的N行每行M个数表示矩阵的内容。

#### 关于输出

每个测试点对应一行输出。
如果存在x种满足条件选取的方法，输出"Found x way(s)"
如果不存在满足条件的方法，输出"It is impossible"

#### 例子输入

```
3 3
0 1 0
0 0 1
1 0 0
4 4
0 0 0 1
1 0 0 0
1 1 0 1
0 1 0 0
```

#### 例子输出

```
Found 1 way(s)
It is impossible
```

#### 提示信息

改变了输出的内容，原来的dfs可能超时。

```cpp
#include <bits/stdc++.h>
using namespace std;

static constexpr int MAX_N = 18;
static constexpr int MAX_M = 302;
static bool board[MAX_N][MAX_M];

int N, M;
// 用mask表示选取这些行对应的选法
int memo[(1u << 16) + 1][MAX_N + 1];
// 用cnt统计每列1出现的次数
int cnt[MAX_M];

// mask表示当前选取状态的掩码，row表示当前所在行的下标
int dfs(int mask, int row) {
    if (row == N) {
        for (int j = 0; j < M; j++) {
            if (cnt[j] != 1) {
                return 0;
            }
        }
        return 1;
    }
    if (memo[mask][row] != -1) {
        return memo[mask][row];
    }

    int ans = 0;

    // 不选
    ans += dfs(mask, row + 1);

    // 选
    bool valid = true;

    // 先判断1的数量是否超过限制
    for (int j = 0; j < M; j++) {
        if (board[row][j]) {
            if (cnt[j] >= 1) {
                valid = false;
                break;
            }
        }
    }
    if (valid) {
        for (int j = 0; j < M; j++) {
            if (board[row][j]) {
                cnt[j]++;
            }
        }
        ans += dfs(mask | 1 << row, row + 1);
        for (int j = 0; j < M; j++) {
            if (board[row][j])
                cnt[j]--;
        }
    }

    memo[mask][row] = ans;
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    while (cin >> N >> M) {
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < M; j++) {
                cin >> board[i][j];
            }
        }

        memset(memo, -1, sizeof(memo));
        memset(cnt, 0, sizeof(cnt));

        int ways = dfs(0, 0);

        if (ways > 0) {
            cout << "Found " << ways << " way(s)" << endl;
        } else {
            cout << "It is impossible" << endl;
        }
    }

    return 0;
}
```





## Insight

通过跟踪row，实现每个子集只被枚举1次，高效去重

通过mask，作记忆化，防止超时



