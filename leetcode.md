# 动态规划

- **一维 0-1 背包**：先物品，后背包，背包逆序。
- **一维完全背包求最值**：谁先谁后都可以，背包正序。
- **一维完全背包求组合**：先物品，后背包，背包正序。
- **一维完全背包求排列**：先背包，后物品，背包正序。
- **二维背包**：谁先谁后都可以。

## 70.爬楼梯

```python3
class Solution:
    def climbStairs(self, n: int) -> int:
        if n <= 1:
            return n
        dp = [0]*(n+1)
        dp[1] = 1
        dp[2] = 2
        for i in range(3,n+1):
            dp[i] = dp[i-1] + dp[i-2] #爬到第i个阶梯的方式等于到i-1的方式+到i-2的方式
        return dp[-1]
```

## 118.杨辉三角

```python3
class Solution:
    def generate(self, numRows: int) -> List[List[int]]:
        ans = [[1] * (i+1) for i in range(numRows)]#初始化为全1
        for i in range(2,numRows):
            for j in range(1,i):
                ans[i][j] = ans[i-1][j] + ans[i-1][j-1]
        return ans
```

## 198.打劫家舍

```python3
class Solution:
    def rob(self, nums: List[int]) -> int:
        if len(nums)==0:
            return 0
        if len(nums)==1:
            return nums[0]
        dp = [0]*len(nums)
        dp[0] = nums[0]
        dp[1] = max(nums[0],nums[1])#初始化
        for i in range(2,len(nums)):
            dp[i] = max(dp[i-2]+nums[i],dp[i-1])#打劫到第i家，但是偷的话dp[i-2]+nums[i]，不偷dp[i-1]
        return dp[-1]
```

## 279.完全平方数

- 完全背包问题，此次先遍历物或者先遍历背包都可以

```python3
#先物后包
class Solution:
    def numSquares(self, n: int) -> int:
        dp = [float('inf')] * (n+1)
        dp[0]=0
        dp[1]=1
        for i in range(1,int(n**0.5)+1):
            for j in range(i*i,n+1):
                dp[j]=min(dp[j],dp[j-i**2]+1)
        return dp[n]
```

```python3
#先包后物
class Solution:
    def numSquares(self, n: int) -> int:
        dp = [float('inf')] * (n + 1)
        dp[0] = 0

        for i in range(1, n + 1):  # 遍历背包
            for j in range(1, int(i ** 0.5) + 1):  # 遍历物品
                # 更新凑成数字 i 所需的最少完全平方数数量
                dp[i] = min(dp[i], dp[i - j * j] + 1)

        return dp[n]
```

## 322.零钱兑换

- 完全背包问题

```python3
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        dp = [float('inf')] * (amount+1)
        dp[0]=0
        for i in range(1,amount+1):
            for coin in coins:
                if (i-coin)>=0 and dp[i-coin] != float('inf'):#dp[i-coin]如果为inf的话，说明凑出来这个金额是不可能的
                    dp[i] = min(dp[i],dp[i-coin]+1)
        if dp[-1] == float('inf'):
            return -1
        return dp[-1]
```

## 139.单词拆分

- 排列数：先包后物

```python3
class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        wordset = set(wordDict)#List的in 查找是o(N) set的in查找是o(1)基于hash
        l = len(s)
        dp = [False] * (l+1)#dp[i] : 字符串长度为i的话，dp[i]为true，表示可以拆分为一个或多个在字典中出现的单词
        dp[0] = True #这个初始化是为了公式推导
        for i in range(1,l+1):
            for j in range(i):
                if dp[j] and s[j:i] in wordset:
                    dp[i] = True
        return dp[len(s)]
```

## 300.最长递增子序列

- 子序列是可以不连续的

```python3
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        if len(nums)<=1:
            return len(nums)
        dp = [1] * len(nums) #dp[i]表示i之前包括i的以nums[i]结尾的最长递增子序列的长度
        result = 1
        for i in range(1,len(nums)):
            for j in range(i):
                if nums[i]>nums[j]:#大的话说明递增
                    dp[i] = max(dp[i],dp[j]+1)
            result = max(result,dp[i])
        return result
```

## 152.乘积最大子数组

```python3
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        n = len(nums)
        f_max = [0] * n#初始化为0一遍后面的推导
        f_min = [0] * n
        f_max[0] = f_min[0] = nums[0]
        for i in range(1, n):
            x = nums[i]
            # 把 x 加到右端点为 i-1 的（乘积最大/最小）子数组后面，
            # 或者单独组成一个子数组，只有 x 一个元素
            f_max[i] = max(f_max[i - 1] * x, f_min[i - 1] * x, x)#因为可能出现负数的情况
            f_min[i] = min(f_max[i - 1] * x, f_min[i - 1] * x, x)
        return max(f_max)
```

## 416.分割等和子集

- **0-1 背包**：先物后包-背包逆序(防止复用)。

```python3
class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        if sum(nums) % 2 != 0:
            return False
        target = sum(nums) // 2
        dp = [0] * (target + 1)
        for num in nums:
            for j in range(target, num-1, -1):
                dp[j] = max(dp[j], dp[j-num] + num)
        return dp[-1] == target
```

## 32.最长有效括号

- 栈解法

```python3
class Solution:
    def longestValidParentheses(self, s: str) -> int:
        stack = [-1]  # 预置参照物，用于计算从开头开始的有效长度
        result = 0
        
        for i, c in enumerate(s):
            if c == '(':
                stack.append(i)  # 左括号下标入栈，等待匹配
            else:
                stack.pop()      # 遇到右括号，弹出栈顶（可能是左括号，也可能是参照物）
                if not stack:    # 如果栈空了，说明当前右括号无法匹配
                    stack.append(i)  # 将当前下标作为新的“不合法基准点”
                else:
                    # 栈不为空，计算当前有效长度 = 当前下标 - 栈顶下标
                    result = max(result, i - stack[-1])
                    
        return result
```

------

- 多维动态规划

## 62.不同路径

```python3
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [[0]*n for _ in range(m)]
        for i in range(m):
            dp[i][0] = 1
        for j in range(n):
            dp[0][j] = 1
        for i in range(1,m):
            for j in range(1,n):
                dp[i][j] = dp[i-1][j]+dp[i][j-1]
        return dp[m-1][n-1]
```

