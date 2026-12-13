# 12 生成器与 yield

生成器是**懒人版列表**：需要时才算出一个值，不一次性全算完。它是迭代器最常用、最好写的实现方式。

## 1. 生成器函数

带 `yield` 的函数叫生成器函数，调用它**不会立即执行函数体**，而是返回一个生成器对象。

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

g = countdown(3)     # 此时函数体一行都没执行
print(next(g))       # 3，执行到 yield 后暂停
print(next(g))       # 2
print(next(g))       # 1
print(next(g))       # StopIteration
```

和 `return` 的区别：

- `return`：结束函数，返回值，状态全丢
- `yield`：返回一个值但**暂停**，下次 `next()` 从暂停处继续，局部变量都还在

## 2. 生成器本身就是迭代器

```python
from collections.abc import Iterator

def gen():
    yield 1

g = gen()
print(isinstance(g, Iterator))   # True

for x in gen():
    print(x)
```

所以可以直接用 `for` 遍历，不必手动 `next()`。

## 3. 生成器表达式

列表推导式把 `[]` 换成 `()` 就是生成器表达式：

```python
nums = [1, 2, 3, 4]

a = [n * n for n in nums]      # 列表，立刻算完，占内存
b = (n * n for n in nums)      # 生成器，要时才算

print(type(a))   # <class 'list'>
print(type(b))   # <class 'generator'>
print(list(b))   # [1, 4, 9, 16]
```

如果函数只接收一个参数，括号可以省略：

```python
sum(n * n for n in nums)   # 30
```

## 4. 为什么要用生成器

### 省内存

```python
# 一次性生成 1000 万个数字，内存爆炸
big_list = [i for i in range(10_000_000)]

# 几乎不占内存，用的时候才算
big_gen = (i for i in range(10_000_000))
```

### 能表示「无限序列」

```python
def naturals():
    n = 1
    while True:
        yield n
        n += 1

g = naturals()
print(next(g))   # 1
print(next(g))   # 2
```

列表做不到无限，因为列表必须先把所有元素算出来。

### 惰性管道

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.strip()

def long_lines(lines, min_len=10):
    for line in lines:
        if len(line) >= min_len:
            yield line

for line in long_lines(read_lines("big.txt")):
    print(line)
```

两个生成器串成管道，一行行处理大文件，内存始终很低。

## 5. yield from

把另一个生成器的值一个个交出来：

```python
def chain(*iterables):
    for it in iterables:
        yield from it

print(list(chain([1, 2], "ab", (3, 4))))
# [1, 2, 'a', 'b', 3, 4]
```

等价于里面写 `for x in it: yield x`。

## 6. 生成器的坑

**一次性**：遍历完就没了。

```python
g = (x for x in [1, 2])
print(list(g))   # [1, 2]
print(list(g))   # []
```

**不能随机访问**：`g[0]` 不行，只能按顺序 `next()`。

**调试不直观**：值是用到才算的，出错栈和普通列表不同。

## 7. 和本项目的联系

后面做**流式输出（SSE）**时，后端会用一个生成器逐步 yield 模型返回的 token：

```python
async def stream_answer(prompt: str):
    # 伪代码：边从模型收 token，边 yield 给响应
    async for token in model_stream(prompt):
        yield token
```

这就是「一个字一个字冒出来」的底层机制——不是等整段答案生成完再发，而是生成多少发多少。理解 `yield` 的暂停/恢复，就理解了流式输出。

## 8. 小练习

```python
# 1. 斐波那契数列生成器
def fib(limit):
    a, b = 0, 1
    while a < limit:
        yield a
        a, b = b, a + b

print(list(fib(10)))   # [0, 1, 1, 2, 3, 5, 8]

# 2. 对比列表和生成器内存
import sys
a = [i for i in range(1000)]
b = (i for i in range(1000))
print(sys.getsizeof(a), sys.getsizeof(b))

# 3. 惰性过滤
nums = (i for i in range(10))
evens = (n for n in nums if n % 2 == 0)
print(list(evens))   # [0, 2, 4, 6, 8]
```
