# 题目 Z字形变换

#### 题目描述

将一个给定的不超过1000个符号的字符串S，根据给定的不超过1000的行数numRows，以从上往下，从左到右进行“Z”字形排列（即，从第1行垂直往下排，直至最后1行，然后，再按斜线往上到最上面第1行；再垂直往下，...，如此反复，直至所有符号排完）。

比如输入字符串为 “PEKINGUNIVERSITY”，行数numRows为3时，排列如下：

![2](F:\LycheeYummy__CS&AI__Archive\data structure & algorithm\LycheeYummyAlgorithmNotes\01 枚举&模拟&变换\模拟\字符串模拟\Z字形变换示意图\2.png)

之后，你的输出需要从左往右逐行读取，产生一个新的字符串，上例的输出应该为：“PNISEIGNVRIYKUET”。

如输入字符串为"PAYPALISHIRING"，行数numRows为4时，排列如下：

![1](F:\LycheeYummy__CS&AI__Archive\data structure & algorithm\LycheeYummyAlgorithmNotes\01 枚举&模拟&变换\模拟\字符串模拟\Z字形变换示意图\1.png)

则输出将为：“PINALSIGYAHRPI"。

#### 关于输入

输入为一行，字符串S和numRows，中间以空格分隔（字符串S的长度：1 <= len(S) <= 1000；行数numRows满足：1 <= numRows <= 1000）

#### 关于输出

输出为一行变换后的符号串

#### 例子输入

```
A 1
```

#### 例子输出

```
A
```

#### 提示信息

1 <= len(S) <= 1000
S由英文字母(小写和大写)，","和“.”
1 <= numRows <= 1000



```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    //模拟列号的变化：PEKINGUNIVERSITY 1232123
    int numRows;
    string S;
    cin>> S >> numRows;
    int n = S.size();
    vector<string> parts(numRows);
    for(int i = 0; i < n;){
        for(int j = 0; j < numRows&&i<n; j++, i++){
            parts[j]+=S[i];
        }
        for(int j = numRows-2; j>0&&i<n; j--, i++){
            parts[j]+=S[i];
        }
    }
    string ans;
    for(auto p : parts){
        ans += p;
    }
    cout<<ans<<endl;
    return 0;
}
```



