[213. 打家劫舍 II](https://leetcode.cn/problems/house-robber-ii/)

你是一个专业的小偷，计划偷窃沿街的房屋，每间房内都藏有一定的现金。这个地方所有的房屋都 **围成一圈** ，这意味着第一个房屋和最后一个房屋是紧挨着的。同时，相邻的房屋装有相互连通的防盗系统，**如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警** 。

给定一个代表每个房屋存放金额的非负整数数组，计算你 **在不触动警报装置的情况下** ，今晚能够偷窃到的最高金额。

 

**示例 1：**

```
输入：nums = [2,3,2]
输出：3
解释：你不能先偷窃 1 号房屋（金额 = 2），然后偷窃 3 号房屋（金额 = 2）, 因为他们是相邻的。
```

**示例 2：**

```
输入：nums = [1,2,3,1]
输出：4
解释：你可以先偷窃 1 号房屋（金额 = 1），然后偷窃 3 号房屋（金额 = 3）。
     偷窃到的最高金额 = 1 + 3 = 4 。
```

**示例 3：**

```
输入：nums = [1,2,3]
输出：3
```

 

**提示：**

- `1 <= nums.length <= 100`
- `0 <= nums[i] <= 1000`



```cpp
class Solution {
public:
    static constexpr int MAX_LEN = 104;
    int a[2*MAX_LEN];
    int dp[MAX_LEN];
    int rob(vector<int>& nums) {
        //环形数组复制两份
        //dp[i]表示从第一个偷到第i个，偷窃到的最高金额
        //状态转移：dp[i] = max(dp[i-2]+a[i],dp[i-1]); 偷这个/不偷这个
        //边界处理：dp[0] = a[0] dp[1] = max(a[0],a[1])
        //枚举起点即可
        int n = nums.size();
        int ans = nums[0];
        if(n==1){
            return ans;
        }

        for(int i = 0; i < n; i++){
            a[i] = nums[i];
            a[i+n]=nums[i];
        }
        for(int start = 0; start < n; start++){

            //按照选第一个/不选第一个分类，取最大值
            dp[0] = a[start];
            dp[1] = a[start];

            //选第一个，不能选最后一个
            for(int i = 2; i < n-1; i++){
                dp[i] = max(dp[i-2]+a[start+i],dp[i-1]);
            }
            ans = max(dp[n-2],ans);

            dp[0] = 0;
            dp[1] = a[start+1];
            //不选第一个，可以选最后一个
            for(int i = 2; i < n; i++){
                dp[i] = max(dp[i-2]+a[start+i],dp[i-1]);
            }

            ans = max(dp[n-1],ans);
        }
        
        return ans;
    }
};
//2 3 2 2 3 2
```

