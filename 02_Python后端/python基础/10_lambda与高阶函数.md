# 10 lambda 与高阶函数

## 1. lambda 是什么

lambda 是**匿名函数**：没有名字，用完即扔的小函数。

```python
f = lambda a, b: a + b
print(f(1, 2))    # 3
```

语法：

```text
lambda 参数列表: 表达式
```

等价于：

```python
def f(a, b):
    return a + b
```

## 2. lambda 的限制

lambda 只能写**一个表达式**，这个表达式的结果自动返回。不能写 `if` 语句块、`for` 循环、多行语句。

可以写条件表达式（三元表达式）：

```python
f = lambda n: "偶数" if n % 2 == 0 else "奇数"
print(f(4))    # 偶数
```

但别硬塞复杂逻辑进 lambda，那样不如写 `def`。

## 3. 最常见的用法：给 sorted 当 key

```python
users = [
    {"name": "张三", "age": 20},
    {"name": "李四", "age": 18},
]

users.sort(key=lambda u: u["age"])
print(users)
# [{'name': '李四', 'age': 18}, {'name': '张三', 'age': 20}]
```

字符串排序：

```python
names = ["Bob", "alice", "Charlie"]
print(sorted(names, key=lambda s: s.lower()))
# ['alice', 'Bob', 'Charlie']
```

反向排序：

```python
print(sorted(names, reverse=True))
```

## 4. map：对每个元素做转换

```python
nums = [1, 2, 3]
result = list(map(lambda n: n * 2, nums))
print(result)   # [2, 4, 6]
```

Python 3 里 `map` 返回迭代器，要 `list()` 才看到列表。

多数情况下列表推导式更清晰：

```python
result = [n * 2 for n in nums]
```

## 5. filter：按条件过滤

```python
nums = [1, 2, 3, 4]
result = list(filter(lambda n: n % 2 == 0, nums))
print(result)   # [2, 4]
```

等价的列表推导式：

```python
result = [n for n in nums if n % 2 == 0]
```

## 6. 高阶函数是什么

**高阶函数 = 能接收函数作为参数，或返回函数的函数。**

`sorted` / `map` / `filter` 都是高阶函数，因为它们接收 `key=` 或函数参数。

自己写一个：

```python
def apply(func, value):
    return func(value)

print(apply(lambda x: x * 2, 5))    # 10
```

返回函数的函数：

```python
def make_adder(n):
    return lambda x: x + n

add5 = make_adder(5)
print(add5(10))    # 15
```

## 7. lambda vs def

| | lambda | def |
| --- | --- | --- |
| 名字 | 匿名 | 有名字 |
| 内容 | 单个表达式 | 多条语句 |
| return | 自动返回 | 显式写 |
| 适合 | 一次性小逻辑 | 复杂、复用逻辑 |

原则：**能一眼看懂就用 lambda，看不懂就写 def**。代码是给人读的。

## 8. 小练习

```python
# 1. 按字符串长度排序
words = ["apple", "hi", "banana"]
print(sorted(words, key=lambda s: len(s)))

# 2. 过滤出成年用户
users = [{"name": "a", "age": 17}, {"name": "b", "age": 20}]
print(list(filter(lambda u: u["age"] >= 18, users)))

# 3. 用 map 把字符串转大写
print(list(map(lambda s: s.upper(), ["a", "b"])))

# 4. 对比：列表推导式写法
print([s.upper() for s in ["a", "b"]])
```
