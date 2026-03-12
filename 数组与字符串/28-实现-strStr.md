# 28. 实现 strStr()

## 题目描述

给定一个 haystack 字符串和一个 needle 字符串，在 haystack 中找出 needle 字符串出现的第一个位置（下标从 0 开始）。如果不存在，则返回 -1。

**说明**：

当 needle 是空字符串时，我们应当返回什么值呢？这是一个在面试中很好的问题。

对于本题而言，当 needle 是空字符串时我们应当返回 0 。这与 C 语言的 strstr() 以及 Java 的 indexOf() 定义相符。

### 示例

**示例 1：**
```
输入：haystack = "hello", needle = "ll"
输出：2
```

**示例 2：**
```
输入：haystack = "aaaaa", needle = "bba"
输出：-1
```

**示例 3：**
```
输入：haystack = "", needle = ""
输出：0
```

### 提示

- 0 <= haystack.length, needle.length <= 5 * 10^4
- haystack 和 needle 仅由小写英文字符组成

## 思路分析

本题是经典的字符串匹配问题，考察字符串处理和算法优化。

### 方法一：简单遍历（暴力匹配）

**基本思路**：枚举 haystack 中每个可能的起始位置，检查从该位置开始的子串是否与 needle 匹配。

**具体步骤**：
1. 遍历 haystack，枚举可能的起始位置 i（0 到 n-m）
2. 对于每个位置 i，检查 haystack[i:i+m] == needle
3. 如果匹配成功，返回 i
4. 如果遍历完成没有找到匹配，返回 -1

**复杂度分析**：
- 时间复杂度：O(n * m)，最坏情况下需要检查每个位置
- 空间复杂度：O(1)

### 方法二：KMP 算法（进阶最优解）

**为什么需要 KMP**：
- 暴力匹配在每次匹配失败后只能移动一个字符
- KMP 利用已匹配的信息，避免重复比较
- 当匹配失败时，利用前缀表（failure function）跳过不必要的比较

**核心概念 - 前缀表**：
- 前缀表记录了每个位置的最长相等前后缀长度
- 例如 "aabaaa" 的前缀表为 [0, 1, 0, 1, 2, 2]
- 这个表告诉我们：当匹配失败时，应该回退到哪个位置继续匹配

**前缀表的作用**：
- 当 needle[j] 与 haystack[i] 匹配失败时
- 不需要回退 haystack 的指针 i
- 只需要将 needle 的指针 j 回退到 prefix[j-1] 的位置继续匹配

**KMP 算法流程**：
1. 预处理 needle，构建前缀表（O(m)）
2. 在 haystack 上进行匹配（O(n)）
3. 总时间复杂度：O(n + m)

### 方法三：Sunday 算法（了解即可）

Sunday 算法是另一种字符串匹配算法，感兴趣可以了解。

### 方法对比

| 方法 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| 暴力匹配 | O(n * m) | O(1) | 简单直接 |
| KMP | O(n + m) | O(m) | **推荐**，经典算法 |
| Sunday | O(n) | O(1) | 了解即可 |

## Python3 实现

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        """
        方法一：暴力匹配

        时间复杂度：O(n * m)
        空间复杂度：O(1)
        """
        if not needle:
            return 0

        n, m = len(haystack), len(needle)

        # 枚举起始位置
        for i in range(n - m + 1):
            # 检查从 i 开始的子串是否匹配
            if haystack[i:i+m] == needle:
                return i

        return -1

    def strStr_kmp(self, haystack: str, needle: str) -> int:
        """
        方法二：KMP 算法

        时间复杂度：O(n + m)
        空间复杂度：O(m)
        """
        if not needle:
            return 0

        # 第一步：构建前缀表
        def build_prefix(pattern):
            m = len(pattern)
            prefix = [0] * m  # prefix[i] 表示 pattern[0:i+1] 的最长相等前后缀长度
            j = 0  # j 是前缀末尾，i 是后缀末尾

            for i in range(1, m):
                # 当匹配失败时，回退到 prefix[j-1]
                while j > 0 and pattern[i] != pattern[j]:
                    j = prefix[j-1]

                # 如果匹配成功，j++
                if pattern[i] == pattern[j]:
                    j += 1

                # 记录 prefix[i]
                prefix[i] = j

            return prefix

        # 第二步：匹配
        n, m = len(haystack), len(needle)
        prefix = build_prefix(needle)
        j = 0  # needle 的指针

        for i in range(n):  # haystack 的指针
            # 当匹配失败时，利用前缀表回退
            while j > 0 and haystack[i] != needle[j]:
                j = prefix[j-1]

            # 如果匹配成功，j++
            if haystack[i] == needle[j]:
                j += 1

            # 完全匹配，返回起始位置
            if j == m:
                return i - m + 1

        return -1
```

## Go 实现

```go
func strStr(haystack string, needle string) int {
    // 方法一：暴力匹配
    if len(needle) == 0 {
        return 0
    }

    n, m := len(haystack), len(needle)

    for i := 0; i <= n-m; i++ {
        if haystack[i:i+m] == needle {
            return i
        }
    }

    return -1
}

func strStrKMP(haystack string, needle string) int {
    // 方法二：KMP 算法
    if len(needle) == 0 {
        return 0
    }

    // 构建前缀表
    buildPrefix := func(pattern string) []int {
        m := len(pattern)
        prefix := make([]int, m)
        j := 0

        for i := 1; i < m; i++ {
            for j > 0 && pattern[i] != pattern[j] {
                j = prefix[j-1]
            }
            if pattern[i] == pattern[j] {
                j++
            }
            prefix[i] = j
        }

        return prefix
    }

    // 匹配
    n, m := len(haystack), len(needle)
    prefix := buildPrefix(needle)
    j := 0

    for i := 0; i < n; i++ {
        for j > 0 && haystack[i] != needle[j] {
            j = prefix[j-1]
        }
        if haystack[i] == needle[j] {
            j++
        }
        if j == m {
            return i - m + 1
        }
    }

    return -1
}
```
