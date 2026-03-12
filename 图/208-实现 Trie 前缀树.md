# 208. 实现 Trie (前缀树)

## 题目描述

实现 Trie 类：
- Trie() 初始化前缀树对象
- void insert(String word) 向前缀树中插入字符串 word
- boolean search(String word) 如果字符串 word 在前缀树中，返回 true；否则，返回 false
- boolean startsWith(String prefix) 如果之前已经插入的字符串 word 的前缀之一为 prefix ，返回 true ；否则，返回 false

## 思路分析

**字典树**

1. 使用节点类存储 children 字典和 is_end 标志
2. 插入：遍历字符，创建不存在的节点
3. 搜索：遍历字符，检查是否存在
4. 前缀搜索：同搜索，但不检查 is_end

时间复杂度 O(n)，空间复杂度 O(n)。

## Python3 实现

```python
class Trie:
    def __init__(self):
        self.children = {}
        self.is_end = False

    def insert(self, word: str) -> None:
        node = self
        for char in word:
            if char not in node.children:
                node.children[char] = Trie()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        return self._find_node(prefix) is not None

    def _find_node(self, prefix: str):
        node = self
        for char in prefix:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
```

## Go 实现

```go
type Trie struct {
    children map[string]*Trie
    isEnd    bool
}

func Constructor() Trie {
    return Trie{children: make(map[string]*Trie)}
}

func (t *Trie) Insert(word string) {
    node := t
    for _, c := range word {
        ch := string(c)
        if _, ok := node.children[ch]; !ok {
            node.children[ch] = &Trie{children: make(map[string]*Trie)}
        }
        node = node.children[ch]
    }
    node.isEnd = true
}

func (t *Trie) Search(word string) bool {
    node := t.findNode(word)
    return node != nil && node.isEnd
}

func (t *Trie) StartsWith(prefix string) bool {
    return t.findNode(prefix) != nil
}

func (t *Trie) findNode(prefix string) *Trie {
    node := t
    for _, c := range prefix {
        ch := string(c)
        if _, ok := node.children[ch]; !ok {
            return nil
        }
        node = node.children[ch]
    }
    return node
}
