[1201. 丑数 III](https://leetcode.cn/problems/ugly-number-iii/)

丑数是可以被 `a` **或** `b` **或** `c` 整除的 **正整数** 。

给你四个整数：`n` 、`a` 、`b` 、`c` ，请你设计一个算法来找出第 `n` 个丑数。

 **示例 1：**

```
输入：n = 3, a = 2, b = 3, c = 5
输出：4
解释：丑数序列为 2, 3, 4, 5, 6, 8, 9, 10... 其中第 3 个是 4。
```

**示例 2：**

```
输入：n = 4, a = 2, b = 3, c = 4
输出：6
解释：丑数序列为 2, 3, 4, 6, 8, 9, 10, 12... 其中第 4 个是 6。
```

**示例 3：**

```
输入：n = 5, a = 2, b = 11, c = 13
输出：10
解释：丑数序列为 2, 4, 6, 8, 10, 11, 12, 13... 其中第 5 个是 10。
```

 **提示：**

- `1 <= n, a, b, c <= 109`
- `1 <= a * b * c <= 1018`
- 本题结果在 `[1, 2 * 109]` 的范围内



## 题意分析

丑数定义：能被 $a$、$b$、$c$ 中至少一个整除的正整数。要求找出第 $n$ 个丑数。

关键观察：对于任意整数 $x$，在区间 $[1, x]$ 内丑数的个数是单调递增的。设 $f(x)$ 表示 $[1, x]$ 内丑数的个数，则 $f(x)$ 随 $x$ 单调不减。因此第 $n$ 个丑数就是使 $f(x) \geq n$ 成立的最小 $x$，可以用**二分查找**求解。

## 核心：容斥原理计数

$f(x)$ 就是 $[1, x]$ 中能被 $a$ **或** $b$ **或** $c$ 整除的数的个数。由容斥原理：

$$
f(x) = \left\lfloor \frac{x}{a} \right\rfloor + \left\lfloor \frac{x}{b} \right\rfloor + \left\lfloor \frac{x}{c} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(a,b)} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(a,c)} \right\rfloor - \left\lfloor \frac{x}{\text{lcm}(b,c)} \right\rfloor + \left\lfloor \frac{x}{\text{lcm}(a,b,c)} \right\rfloor
$$

其中三项相加，减去两两公倍数，再加回三者公倍数，恰好避免重复计数。四个最小公倍数可以预处理，之后每次计算 $f(x)$ 只需 $O(1)$ 时间。

## 二分查找

- 下界 $lo = 1$
- 上界 $hi = 2 \times 10^9$（题目保证结果在此范围内）
- 每次取 $mid$，若 $f(mid) \geq n$，说明第 $n$ 个丑数不超过 $mid$，令 $hi = mid$；否则令 $lo = mid + 1$
- 最终 $lo$ 即为答案

## 代码

```cpp
class Solution {
public:
    int nthUglyNumber(int n, int a, int b, int c) {
        // 预处理四个最小公倍数，使得每次计算 f(x) 只需要 O(1) 时间
        long long lab = lcm((long long)a, (long long)b);
        long long lac = lcm((long long)a, (long long)c);
        long long lbc = lcm((long long)b, (long long)c);
        long long labc = lcm(lab, (long long)c);

        // 容斥原理：计算 [1, x] 中丑数的个数
        auto countUgly = [&](long long x) -> long long {
            return x / a + x / b + x / c - x / lab - x / lac - x / lbc + x / labc;
        };

        // 二分最小的满足 f(x) >= n 的 x，即为第 n 个丑数
        long long lo = 1, hi = 2000000000LL;
        while (lo < hi) {
            long long mid = lo + (hi - lo) / 2;
            if (countUgly(mid) >= n) {
                hi = mid;
            } else {
                lo = mid + 1;
            }
        }
        return (int)lo;
    }
};
```









```cpp
class Solution {
public:
    int nthUglyNumber(int n, int a, int b, int c) {
        // 预处理四个最小公倍数，使得每次计算 f(x) 只需要 O(1) 时间
        long long lab = lcm((long long)a, (long long)b);
        long long lac = lcm((long long)a, (long long)c);
        long long lbc = lcm((long long)b, (long long)c);
        long long labc = lcm(lab, (long long)c);

        // 容斥原理：计算 [1, x] 中丑数的个数
        auto countUgly = [&](long long x) -> long long {
            return x / a + x / b + x / c - x / lab - x / lac - x / lbc + x / labc;
        };

        // 二分最小的满足 f(x) >= n 的 x，即为第 n 个丑数
        long long lo = 1, hi = 2000000000LL;
        while (lo < hi) {
            long long mid = lo + (hi - lo) / 2;
            if (countUgly(mid) >= n) {
                hi = mid;
            } else {
                lo = mid + 1;
            }
        }
        return (int)lo;
    }
};
```

