[1406. 石子游戏 III](https://leetcode.cn/problems/stone-game-iii/)

Alice 和 Bob 继续他们的石子游戏。几堆石子 **排成一行** ，每堆石子都对应一个得分，由数组 `stoneValue` 给出。

Alice 和 Bob 轮流取石子，**Alice** 总是先开始。在每个玩家的回合中，该玩家可以拿走剩下石子中的的前 **1、2 或 3 堆石子** 。比赛一直持续到所有石头都被拿走。

每个玩家的最终得分为他所拿到的每堆石子的对应得分之和。每个玩家的初始分数都是 **0** 。

比赛的目标是决出最高分，得分最高的选手将会赢得比赛，比赛也可能会出现平局。

假设 Alice 和 Bob 都采取 **最优策略** 。

如果 Alice 赢了就返回 `"Alice"` *，*Bob 赢了就返回 `"Bob"`*，*分数相同返回 `"Tie"` 。

 

**示例 1：**

```
输入：values = [1,2,3,7]
输出："Bob"
解释：Alice 总是会输，她的最佳选择是拿走前三堆，得分变成 6 。但是 Bob 的得分为 7，Bob 获胜。
```

**示例 2：**

```
输入：values = [1,2,3,-9]
输出："Alice"
解释：Alice 要想获胜就必须在第一个回合拿走前三堆石子，给 Bob 留下负分。
如果 Alice 只拿走第一堆，那么她的得分为 1，接下来 Bob 拿走第二、三堆，得分为 5 。之后 Alice 只能拿到分数 -9 的石子堆，输掉比赛。
如果 Alice 拿走前两堆，那么她的得分为 3，接下来 Bob 拿走第三堆，得分为 3 。之后 Alice 只能拿到分数 -9 的石子堆，同样会输掉比赛。
注意，他们都应该采取 最优策略 ，所以在这里 Alice 将选择能够使她获胜的方案。
```

**示例 3：**

```
输入：values = [1,2,3,6]
输出："Tie"
解释：Alice 无法赢得比赛。如果她决定选择前三堆，她可以以平局结束比赛，否则她就会输。
```

 

**提示：**

- `1 <= stoneValue.length <= 5 * 104`
- `-1000 <= stoneValue[i] <= 1000`

 ## 代码一、记忆化递归（正推）

```cpp
class Solution {
public:
    vector<int> s;      // s[i] = sum(stoneValue[i-1 .. n-1])，1-based
    vector<int> memo;
    int n;

    // 设f[i]表示在第i,i+1...n堆石子中，当前玩家能拿到的最多石子
    // 设S[i...n]表示第i到第n堆石子价值和
    // 如果当前玩家拿第i堆，对手会在i+1...n中拿最多石子
    // 则f[i] = S[i...n] - f[i+1]
    // 如果当前玩家拿第i,i+1堆，对手会在i+2...n中拿最多石子
    // 则f[i] = S[i...n] - f[i+2]
    // 如果当前玩家拿第i,i+1,i+2堆，对手会在i+3...n中拿最多石子
    // 则f[i] = S[i...n] - f[i+3]
    // 三者取最大值，得到f[i] = max(S[i...n]-f[j]) =
    // S[i...n]-min(f[j]),j=i+1,i+2,i+3; 采用递归进行自顶向下的递推
    // 用后缀数组作优化，快速求出S[i...n]
    int dfs(int i) {
        if (i > n){
            return 0;
        }
        if (memo[i] != -1){
            return memo[i];
        }
        int mn = INT_MAX;
        for (int k = 1; k <= 3 && i + k <= n + 1;k++){
            mn = min(mn, dfs(i + k));
        }
        return memo[i] = s[i] - mn;
    }

    string stoneGameIII(vector<int>& stoneValue) {
        n = stoneValue.size();
        s.assign(n + 2, 0);          // 下标 1..n+1，s[n+1]=0
        for (int i = n; i >= 1; --i)
            s[i] = s[i + 1] + stoneValue[i - 1];

        memo.assign(n + 2, -1);

        int alice = dfs(1);
        int total = s[1];            // 总和
        if (2 * alice > total){
            return "Alice";
        }
        if (2 * alice == total){
            return "Tie";
        }
        return "Bob";
    }
};
```

## 代码二、逆推

设计状态研究“多得的分”

```cpp
class Solution {
public:
    string stoneGameIII(vector<int>& stoneValue) {
        int n = stoneValue.size();
        
        vector<int> f(n + 1, INT_MIN);
        // 边界情况，当没有石子时，分数为 0
        f[n] = 0;
        for (int i = n - 1; i >= 0; --i) {
            int pre = 0;
            for (int j = i + 1; j <= i + 3 && j <= n; ++j) {
                pre += stoneValue[j - 1];
                f[i] = max(f[i], pre - f[j]);
            }
        }
        
        if (f[0] == 0) {
            return "Tie";
        }
        else {
            return f[0] > 0 ? "Alice" : "Bob";
        }
    }
};class Solution {
public:
    string stoneGameIII(vector<int>& stoneValue) {
        int n = stoneValue.size();
        vector<int> suffix(n + 1, 0);
        for (int i = n - 1; i >= 0; --i)
            suffix[i] = stoneValue[i] + suffix[i + 1];
        vector<int> dp(n + 3, 0);
        int sum = 0;
        for (int i = n - 1; i >= 0; --i) {
            sum += stoneValue[i];
            dp[i] = sum - min({dp[i + 1], dp[i + 2], dp[i + 3]});
        }
        int alice = dp[0], bob = suffix[0] - dp[0];
        if (alice > bob) return "Alice";
        else if (alice < bob) return "Bob";
        else return "Tie";
    }
};