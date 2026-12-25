


[3518. 最小回文排列 II](https://leetcode.cn/problems/smallest-palindromic-rearrangement-ii/)



给你一个 **回文** 字符串 `s` 和一个整数 `k`。

返回 `s` 的按字典序排列的 **第 k 小** 回文排列。如果不存在 `k` 个不同的回文排列，则返回空字符串。

**注意：** 产生相同回文字符串的不同重排视为相同，仅计为一次。

如果一个字符串从前往后和从后往前读都相同，那么这个字符串是一个 **回文** 字符串。

**排列** 是字符串中所有字符的重排。

如果字符串 `a` 按字典序小于字符串 `b`，则表示在第一个不同的位置，`a` 中的字符比 `b` 中的对应字符在字母表中更靠前。
如果在前 `min(a.length, b.length)` 个字符中没有区别，则较短的字符串按字典序更小。

 

 

**示例 1：**

**输入：** s = "abba", k = 2

**输出：** "baab"

**解释：**

- `"abba"` 的两个不同的回文排列是 `"abba"` 和 `"baab"`。
- 按字典序，`"abba"` 位于 `"baab"` 之前。由于 `k = 2`，输出为 `"baab"`。

**示例 2：**

**输入：** s = "aa", k = 2

**输出：** ""

**解释：**

- 仅有一个回文排列：`"aa"`。
- 由于 `k = 2` 超过了可能的排列数，输出为空字符串。

**示例 3：**

**输入：** s = "bacab", k = 1

**输出：** "abcba"

**解释：**

- `"bacab"` 的两个不同的回文排列是 `"abcba"` 和 `"bacab"`。
- 按字典序，`"abcba"` 位于 `"bacab"` 之前。由于 `k = 1`，输出为 `"abcba"`。

 

**提示：**

- `1 <= s.length <= 104`
- `s` 由小写英文字母组成。
- 保证 `s` 是回文字符串。
- `1 <= k <= 106`


```cpp
class Solution {
public:
    string smallestPalindrome(string s, int k) {
        // 本质仍然是“第K个排列”
        // 首先统计不同字母的出现频率，如果奇数频率的字母>=2个，无法构成回文串
        // 如果奇数频率的字母有1个，能构成回文串，这些字母放在正中间
        // 任何一个回文排列被拆分为L+mid+R，其中mid可为空，L与R互为镜像
        // 设两个排列P1 = L1 + mid1 + R1, P2 = L2 + mid2 + R2
        // ，显然它们等长且mid1=mid2 若L1 = L2 由镜像性 P1 = P2 若L1 = L2
        // 在第i个位置出现不同，则这是P1和P2第一个出现不同的位置，后面的字符不参与字典序比较，故L1
        // < L2等价于 P1 < P2 因此整个回文排列的字典序只由前半部分的字典序决定
        int cnt[128] = {0};
        for (char c : s) {
            cnt[c]++;
        }
        vector<char> odd;
        int odd_freq = 0;
        for (char i = 'a'; i <= 'z'; i++) {
            odd_freq += cnt[i] & 1;
            odd.push_back(i);
        }
        if (odd_freq > 1) {
            return "";
        }
        // 试填法+组合数学计算其后的排列数
        string left, mid;
        for (char c = 'a'; c <= 'z'; ++c) {
            if (cnt[c] & 1){
                mid += c;
            }
            cnt[c] /= 2; // 左半边可用的字符数
        }

        int halfLen = s.size() / 2;
        for (int pos = 0; pos < halfLen; ++pos) {
            bool found = false;

            for (char c = 'a'; c <= 'z'; ++c) {
                if (cnt[c] == 0){
                    continue;
                }
                cnt[c]--; // 试填 c

                long long ways = 1;
                int used = 0;
                for (char x = 'a'; x <= 'z' && ways < k; ++x) {
                    // 插入 cnt[x] 个相同字符，排列数乘 C(total, cnt[x])
                    int total = used + cnt[x];
                    int r = min(used, cnt[x]);
                    for (int j = 1; j <= r && ways < k; ++j) {
                        ways = ways * (total - r + j) / j;
                    }
                    used = total;
                }

                if (ways >= k) {
                    left += c;
                    found = true;
                    break;
                }

                k -= ways; // 跳过当前位置填 c 的所有排列
                ++cnt[c];
            }

            if (!found){
                 return "";
            }
               
        }

        if (k != 1){
            return ""; // 左半边为空时也只有一种排列
        }
            
        return left + mid + string(left.rbegin(), left.rend());
    }
};
```