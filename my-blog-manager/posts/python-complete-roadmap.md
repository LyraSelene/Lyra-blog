---
title: "Python 全知识地图：先把路认出来，再一块一块走"
date: "2026-11-26 23:50:00"
description: "把 Python 从语法、数据结构、函数和面向对象，一直整理到异步、类型、测试、性能和工程实践。不是把标准库背完，而是先知道每一类问题应该去哪里找。"
cover: "/images/anon-background.webp"
tags: ["Python", "学习笔记", "知识地图"]
---

## 先说明一下“所有”是什么意思

这篇标题写了“全知识地图”，但 Python 的标准库和第三方生态太大了，不可能在一篇文章里把每个模块的每个函数都讲完。这里的“所有”，指的是一门 Python 课程和日常编程会遇到的主要知识分支：先知道它们解决什么问题、基本写法是什么、常见错误在哪里。

我现在还在学 CS61A，所以文章里有些高级部分只是先认路。看到 `async`、类型系统或者打包工具时，知道它们属于哪一层，已经比完全没见过好。以后真正用到，再单独深入。

## 一张总地图

可以先把 Python 分成这些层：

1. **读懂代码**：字面量、变量、表达式、语句、缩进和求值顺序。
2. **写出流程**：条件、循环、函数、递归和异常处理。
3. **组织数据**：字符串、列表、元组、字典、集合和自定义对象。
4. **组织程序**：作用域、闭包、高阶函数、模块、包和类。
5. **处理外部世界**：文件、网络、数据库、命令行和序列化。
6. **写得更可靠**：类型提示、测试、日志、调试、格式化和项目结构。
7. **写得更高效**：迭代器、生成器、并发、异步、性能分析和内存。
8. **发布和维护**：虚拟环境、依赖管理、打包、版本控制和安全。

每一层都建立在前一层上。现在如果函数调用和列表修改还经常混淆，直接跳去背异步框架，通常只会多记几个看不懂的单词。

## 1. Python 程序是怎么运行的

### 表达式和语句

表达式会求出一个值：

```python
2 + 3 * 4       # 14
len("python")   # 6
```

语句负责做动作，例如绑定名字、定义函数、判断和循环：

```python
x = 3
if x > 0:
    print(x)
```

初学时常把“屏幕显示的东西”和“表达式的返回值”混在一起。交互式环境会显示最后一个表达式的值，但脚本里单独写 `2 + 3` 并不会自动打印。需要输出时写 `print`。

### 名字绑定、对象和身份

```python
a = [1, 2]
b = a
b.append(3)

assert a == [1, 2, 3]
assert a is b
```

变量更准确地说是名字，名字指向对象。`b = a` 只是多一个名字指向同一个列表，不会复制列表。

`==` 比较值，`is` 比较是不是同一个对象。判断是否是 `None` 时常写 `value is None`；比较两个普通数字的值时写 `==`。不要因为某次小整数比较结果看起来一样，就把 `is` 当成 `==`。

### 求值顺序

```python
def noisy(x):
    print("NOISY", x)
    return x + 1

noisy(noisy(2) + noisy(3))
```

先求函数对象和实参，再从内向外完成调用。会先打印 `NOISY 2`、`NOISY 3`，两个返回值相加得到 `7`，最后外层打印 `NOISY 7`。

遇到看不懂的表达式，先拆成中间变量：

```python
left = noisy(2)
right = noisy(3)
answer = noisy(left + right)
```

这不是多余的写法，而是检查求值顺序的办法。

### 缩进和代码块

Python 用缩进表示代码块：

```python
def absolute(x):
    if x < 0:
        return -x
    return x
```

冒号开始一个代码块，缩进决定语句属于哪个块。混用 Tab 和空格、少一个缩进、把 `else` 对错层，都会造成语法或逻辑错误。

## 2. 基本类型和运算

### 数字、布尔值和 `None`

常见内置类型包括 `int`、`float`、`complex`、`bool`、`str`、`list`、`tuple`、`dict`、`set` 和 `NoneType`。

```python
assert type(3) is int
assert type(3.0) is float
assert True == 1
assert False == 0
```

虽然 `bool` 在数值上下文中可以表现得像 `0` 或 `1`，写程序时仍然要把布尔值和整数的含义分开。

### 算术和比较

```python
assert 7 / 2 == 3.5
assert 7 // 2 == 3
assert 7 % 2 == 1
assert 2 ** 4 == 16
assert 3 < 4 <= 4
```

`//` 是向下取整，负数时不是简单截掉小数：`-7 // 2 == -4`。`**` 是乘方，`-2 ** 2` 等于 `-4`，`(-2) ** 2` 才是 `4`。

浮点数有表示误差：

```python
from math import isclose

assert isclose(0.1 + 0.2, 0.3)
```

需要近似比较时用容差，不要直接用 `==` 期待所有小数都精确相等。

### 真值和短路

假值包括 `False`、`None`、`0`、`0.0`、空字符串、空列表、空字典和空集合等。

```python
assert (0 or 5) == 5
assert (3 and 5) == 5
```

`and` 和 `or` 返回操作数本身，`not` 返回布尔值。短路不仅能提高效率，还能避免不该执行的表达式：

```python
if denominator != 0 and numerator / denominator > 1:
    print("大于 1")
```

常见错误是写 `x == 1 or 2`。它实际相当于 `(x == 1) or 2`，几乎总是真。应该写 `x == 1 or x == 2`，或者 `x in (1, 2)`。

### 类型转换

```python
assert int("12") == 12
assert float("3.5") == 3.5
assert str(12) == "12"
```

`input()` 得到字符串。`"3" + "2"` 是拼接，`int("3") + 2` 才是数值相加。类型不支持操作常见 `TypeError`，内容无法转换常见 `ValueError`。

## 3. 条件、循环和控制流

### 条件分支

```python
def classify(x):
    if x > 0:
        return "positive"
    elif x == 0:
        return "zero"
    else:
        return "negative"
```

条件从上到下检查，只进入第一个满足的分支。复杂条件可以先存成名字，避免一行里套太多括号：

```python
valid = age >= 18 and has_id
if valid:
    allow_entry()
```

### `while`

```python
def sum_to(n):
    total, k = 0, 1
    while k <= n:
        total += k
        k += 1
    return total
```

写 `while` 前要明确初始状态、循环条件和每轮更新。缺更新会死循环，边界符号写错会漏掉一项或多算一项。还要考虑 `n = 0`、负数和空输入等边界。

### `for` 和 `range`

```python
for k in range(1, 4):
    print(k)  # 1, 2, 3
```

`range` 的右端点不包含。遍历 `1` 到 `n` 通常写 `range(1, n + 1)`。`range(3)` 是 `0, 1, 2`。

`break` 退出当前循环，`continue` 跳过本轮，`return` 退出整个函数。嵌套循环里要先确认自己想退出的是哪一层。

### 循环不变量

复杂循环最好写一句“每轮开始时什么一定成立”。例如求和循环里，`total` 表示已经处理过的项之和。这样更容易检查初始化和更新是否正确。

## 4. 函数、参数和返回值

### 定义和调用

```python
def square(x):
    """Return the square of x."""
    return x * x

assert square(4) == 16
```

`def` 创建函数，调用才执行函数体。`square` 是函数对象，`square(4)` 是一次调用。`return` 把结果交回调用者并结束当前函数；没有 `return` 时默认返回 `None`。

### 参数形式

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}"

assert greet("Ada") == "Hello, Ada"
assert greet("Ada", greeting="Hi") == "Hi, Ada"
```

常见参数有位置参数、关键字参数、默认参数、可变位置参数 `*args` 和可变关键字参数 `**kwargs`：

```python
def report(title, *items, **options):
    return title, items, options

assert report("scores", 1, 2, color="red") == (
    "scores", (1, 2), {"color": "red"}
)
```

默认参数只在函数定义时求值。默认列表或字典会跨调用共享，这是常见坑：

```python
def collect(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items
```

### 文档字符串和类型提示

```python
def area(radius: float) -> float:
    """Return the area of a circle."""
    return 3.14159 * radius * radius
```

类型提示帮助阅读、补全和静态检查，但 Python 默认不会因为类型提示不匹配就自动阻止程序运行。它是说明和工具，不是运行时验证本身。

### 纯函数和副作用

纯函数只依赖参数并返回结果，不修改外部状态，比较容易测试。`print`、写文件、修改全局列表、发网络请求都属于副作用。不是不能用副作用，而是最好把它们放在清楚的位置。

## 5. 字符串和格式化

```python
name = "Ada"
count = 3
message = f"{name} wrote {count} lines"
```

常用操作有索引、切片、拼接、`split`、`join`、`strip`、`replace`、`startswith`、`endswith` 和大小写转换：

```python
parts = "  a,b,c  ".strip().split(",")
assert ":".join(parts) == "a:b:c"
```

字符串不可变。`replace`、`upper` 等方法返回新字符串，不会原地改变原来的对象。

文本和字节要分开：

```python
data = "你好".encode("utf-8")
text = data.decode("utf-8")
assert text == "你好"
```

读文件或网络数据时，编码问题通常发生在 `str` 和 `bytes` 之间转换的边界。不要到处重复编码和解码，先确定接口需要哪一种。

正则表达式适合处理有规律的文本模式，但不必为了拆一个逗号字符串就上正则。使用 `re` 时注意原始字符串：`r"\d+"` 能少处理一层反斜杠。

## 6. 列表、元组、字典和集合

### 列表

```python
items = [1, 2]
items.append(3)
items.extend([4, 5])
last = items.pop()
assert items == [1, 2, 3, 4]
```

`append` 加一个元素，`extend` 加入一组元素，`pop` 删除并返回元素。`append` 和 `sort` 都是原地修改，返回 `None`，不要写成 `items = items.append(3)`。

### 切片和复制

```python
original = [1, 2, 3]
copy = original[:]
copy.append(4)
assert original == [1, 2, 3]
```

切片复制的是外层列表。嵌套列表仍可能共享内部对象：

```python
grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 1
assert grid == [[1, 0, 0], [0, 0, 0]]
```

`[[0] * 3] * 2` 会让两行指向同一个列表，改一行可能两行一起变。

### 元组

元组不可变，适合表示不需要修改的固定组合：

```python
point = (3, 4)
x, y = point
```

单元素元组必须有逗号：`(1,)`。`(1)` 只是整数 `1` 外面加括号。

### 字典

```python
scores = {"math": 90}
scores["python"] = 95
assert scores.get("english", 0) == 0

for subject, score in scores.items():
    print(subject, score)
```

直接取不存在的键会 `KeyError`，`get` 可以提供默认值。`key in mapping` 检查的是键。字典键必须可哈希，列表不能作为键，元组如果内部也都是可哈希对象则可以。

### 集合

```python
unique = set([1, 1, 2, 3])
assert unique == {1, 2, 3}
assert {1, 2} | {2, 3} == {1, 2, 3}
assert {1, 2} & {2, 3} == {2}
```

集合用于去重和集合运算，不保证按索引取值，也不要依赖它打印出的顺序。空集合写 `set()`，因为 `{}` 表示空字典。

### 推导式

```python
squares = [x * x for x in range(5) if x % 2 == 0]
counts = {word: len(word) for word in ["a", "bb"]}
unique_lengths = {len(word) for word in ["a", "bb", "cc"]}
```

推导式适合表达短而清楚的转换。条件嵌套太多、函数调用太多时，展开成普通循环更容易读和调试。

## 7. 作用域、闭包和高阶函数

名字查找大致沿当前局部环境、定义它的外层环境、全局环境和内置环境进行。函数在哪里定义，决定它的词法作用域；不是谁调用它就去谁的局部变量里找。

```python
x = 10

def read_x():
    return x

def caller():
    x = 20
    return read_x()

assert caller() == 10
```

函数里面一旦对名字赋值，Python 默认把它看成局部变量。因此下面会出错：

```python
x = 10

def broken():
    x = x + 1
    return x
```

因为右边读取局部 `x` 时，它还没有绑定。`global` 可以声明使用全局绑定，`nonlocal` 可以修改外层函数绑定，但优先考虑参数和返回值，通常更清楚。

高阶函数可以接收函数或返回函数：

```python
def make_adder(n):
    def adder(x):
        return x + n
    return adder

add_three = make_adder(3)
assert add_three(4) == 7
```

`make_adder(3)` 返回函数，`make_adder(3)(4)` 才返回数字。闭包保存了外层环境中的 `n`，所以 `adder` 以后还可以使用它。

### `lambda` 和延迟读取

```python
def compose(f, g):
    return lambda x: f(g(x))
```

`lambda` 只能写一个表达式。它很适合传递一个短函数，不适合塞进复杂流程。循环中创建 `lambda` 时要注意闭包通常在调用时读取变量；需要保存当时的值，可以用默认参数 `lambda i=i: i`。

### 装饰器

```python
def trace(fn):
    def wrapped(*args, **kwargs):
        print("calling", fn.__name__)
        return fn(*args, **kwargs)
    return wrapped
```

装饰器本质是“接收函数，返回包装后的函数”。`@trace` 大致等价于 `name = trace(name)`。真实项目通常配合 `functools.wraps` 保留原函数名字和文档。

## 8. 递归、迭代器和生成器

### 递归

递归函数必须有基本情况，而且每次调用要更接近基本情况：

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

只写递归调用、不返回它的结果，外层拿不到计算结果。输入没有朝基本情况变小，就会 `RecursionError`。

### 可迭代对象和迭代器

列表、字符串、字典、集合和文件对象等都可以被 `for` 遍历。迭代器保存“下一项走到哪里”的状态，通常只能向前消费：

```python
it = iter([1, 2, 3])
assert next(it) == 1
assert next(it) == 2
```

`for` 会自动调用 `iter` 和 `next`，遇到 `StopIteration` 时结束。可迭代对象不一定就是迭代器；列表可以反复 `iter`，迭代器本身通常不能从头再来。

### 生成器

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

assert list(countdown(3)) == [3, 2, 1]
```

含 `yield` 的函数返回生成器，执行到 `yield` 就暂停，下次 `next` 再继续。生成器适合处理大数据流，因为不必一次把所有结果放进内存。

常见坑是生成器已经被消费过，再遍历时没有内容；还有把生成器表达式误当成已经生成好的列表。需要列表时显式写 `list(generator)`。

## 9. 异常和资源管理

异常表示运行中出现了需要处理的情况：

```python
def parse_int(text):
    try:
        return int(text)
    except ValueError:
        return None
```

`try` 放可能出错的代码，`except` 处理预期异常，`else` 在没有异常时运行，`finally` 无论是否异常都会运行。不要写一个空的 `except Exception: pass` 把真正的 bug 静默吞掉。

自己抛异常：

```python
def set_age(age):
    if age < 0:
        raise ValueError("age must be non-negative")
```

文件、锁、网络连接等资源要确保关闭，常用 `with`：

```python
from pathlib import Path

path = Path("notes.txt")
with path.open(encoding="utf-8") as file:
    content = file.read()
```

`with` 使用上下文管理器的 `__enter__` 和 `__exit__`，即使代码中间抛异常，也能执行清理。路径处理优先考虑 `pathlib.Path`，比手工拼接字符串更不容易混乱。

## 10. 模块、包和依赖环境

模块就是一个 `.py` 文件。`import math`、`from math import sqrt` 和 `import math as m` 的区别在于名字绑定方式。导入时模块顶层代码会执行一次并缓存，所以不要在导入模块时无意中做昂贵操作或产生副作用。

```python
# geometry.py
PI = 3.14159

def area(r):
    return PI * r * r
```

脚本入口常写：

```python
if __name__ == "__main__":
    print(area(2))
```

这样文件被导入时不会自动执行命令行示例。

包通常是一个组织多个模块的目录。项目中还要处理导入路径、相对导入、循环导入和命名冲突。不要把自己的文件命名成 `random.py`、`typing.py` 或 `json.py`，否则可能遮住标准库模块。

虚拟环境把一个项目的依赖隔离开：

```text
python -m venv .venv
```

激活方式依系统不同。依赖文件和锁定版本让别人能复现环境；不要把 `.venv`、密钥和缓存目录提交进 Git。

## 11. 文件、JSON、CSV 和数据库

文件操作要明确模式、编码和资源关闭：

```python
from pathlib import Path

path = Path("data.txt")
path.write_text("hello\n", encoding="utf-8")
assert path.read_text(encoding="utf-8") == "hello\n"
```

常见模式有 `r` 读、`w` 覆盖写、`a` 追加写、`b` 二进制。`w` 会清空原文件，写之前要确认是不是想覆盖。

JSON 适合保存基本数据：

```python
import json

payload = {"name": "Ada", "scores": [90, 95]}
text = json.dumps(payload, ensure_ascii=False)
restored = json.loads(text)
assert restored == payload
```

JSON 只有有限的数据类型，不能直接保存任意 Python 对象。`pickle` 能保存更多 Python 对象，但不要反序列化不可信来源的 pickle 文件，因为它可能执行任意代码。

CSV 读写要注意逗号、引号、换行和编码，优先使用 `csv` 模块，不要自己用 `split(',')` 处理所有 CSV。

数据库操作要使用参数化查询：

```python
cursor.execute("SELECT * FROM users WHERE id = ?", (user_id,))
```

不要把用户输入直接拼进 SQL 字符串。事务提交、回滚和连接关闭也要有明确边界。

## 12. 面向对象：类、实例和继承

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount

account = BankAccount("Ada", 10)
account.deposit(5)
assert account.balance == 15
```

类是创建对象的模板，实例有自己的属性，方法通常接收 `self`。`__init__` 初始化已经创建的实例，不是一般意义上的构造函数返回对象。

类属性在实例之间共享，实例属性通常放在 `self` 上。可变的类属性列表是常见坑：所有实例可能改的是同一份列表。

继承可以复用和扩展行为，组合则是把对象作为另一个对象的组成部分。很多时候组合比深层继承更容易维护。

`__repr__` 用于调试表示，`__str__` 用于更友好的显示。`@property` 可以把方法用属性的形式暴露，但不要为了少写一对括号就滥用。

特殊方法让对象接入 Python 协议，例如 `__len__`、`__iter__`、`__getitem__`、`__eq__`、`__enter__` 和 `__exit__`。理解协议比背所有双下划线名字更重要。

`dataclasses.dataclass` 能减少保存数据类的样板代码；`abc` 可以定义抽象接口；`collections.abc` 提供常见协议的抽象基类。

## 13. 类型系统和数据建模

类型提示可以从简单变量开始：

```python
def average(values: list[float]) -> float:
    return sum(values) / len(values)
```

实际项目会用 `Optional`、联合类型、泛型、`Protocol`、`TypedDict`、`TypeVar` 和 `Callable` 等表达更复杂的接口。类型检查器如 mypy、pyright 能在运行前发现一部分错误，但无法取代运行时检查和测试。

输入来自网络、文件或用户时，即使写了类型提示，也仍然要验证数据。类型提示说的是“我希望这里是什么”，不保证外部数据真的符合。

数据建模时先问：这是简单字典、`dataclass`、普通类，还是需要不可变对象？模型选得合适，后面的代码会少很多特殊判断。

## 14. 测试、调试和日志

### 测试

最小的测试可以用 `assert`，项目中常用 `unittest` 或 pytest。测试应该覆盖正常输入、边界输入和错误输入：

```python
def is_even(n):
    return n % 2 == 0

assert is_even(0)
assert is_even(4)
assert not is_even(3)
```

测试不是只测“最顺利的例子”。空列表、零、负数、重复调用、异常和大输入常常更能发现问题。

### 调试

先读 traceback 最后一行的异常类型和信息，再回到自己写的那一行。必要时插入中间变量、`print` 或断点。调试时一次只改变一个因素，否则不知道是哪一个改动起作用。

### 日志

程序长期运行时用 `logging` 比到处 `print` 更好：

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.info("started")
```

日志应包含足够上下文，但不要记录密码、令牌和个人敏感信息。开发调试信息和用户真正需要看到的错误也要分开。

## 15. 并发、线程、进程和异步

这部分先认概念。并发是多个任务在一段时间内推进，并不一定是同时运行。

- **线程**：共享同一进程的内存，适合等待 I/O，但共享状态需要同步。
- **进程**：内存隔离，适合 CPU 密集任务，创建和通信成本更高。
- **异步**：任务在等待 I/O 时主动让出执行权，常用事件循环调度。

```python
import asyncio

async def main():
    await asyncio.sleep(0.01)
    return "done"

assert asyncio.run(main()) == "done"
```

`async def` 定义协程函数，调用它只得到协程对象，必须 `await` 或交给事件循环执行。协程里调用阻塞的同步函数，仍然会卡住事件循环。共享可变状态、取消任务、异常传播和关闭事件循环，都是异步代码的重点。

Python 的 GIL 会影响多线程 CPU 密集计算，但不等于线程完全没用；I/O 等待、C 扩展和不同 Python 实现的情况要分别看。不要只凭“有 GIL”就决定所有并发方案。

## 16. 性能和内存

先测量再优化。复杂度是第一层判断：列表中间插入通常比末尾追加贵，字典查找平均很快，但最坏情况和哈希对象也要考虑。

```python
import timeit

seconds = timeit.timeit("sum(range(100))", number=1000)
```

大数据处理常用生成器避免一次性加载；重复字符串拼接可以考虑 `str.join`；热点循环再考虑算法、缓存、批量操作或合适的数据结构。

`sys.getsizeof` 只显示对象本身的部分大小，不能简单当成整棵对象图的内存占用。内存泄漏常和仍被引用的对象、缓存、全局列表或未关闭资源有关。

优化后要重新测试正确性，并确认可读性没有被破坏。快一点但错了，仍然是错的。

## 17. 包、项目结构和发布

一个可维护的项目通常有清楚的源码目录、测试目录、项目说明、依赖声明和配置。常见工具包括：

- `venv` 或其他环境工具：隔离环境。
- `pip`：安装包。
- `pyproject.toml`：现代 Python 项目的构建和工具配置入口。
- formatter：统一格式。
- linter：发现风格和潜在问题。
- type checker：检查类型假设。
- test runner：运行测试。

版本控制里不要提交 `.venv`、构建产物、缓存、密钥和本机路径。配置和秘密放环境变量或安全的秘密管理服务，代码里不要硬编码令牌。

发布包时要确认许可证、版本号、依赖范围、README、变更记录和可复现构建。导入名、分发名和项目名可能不同，安装失败时先看实际包名和当前解释器。

## 18. 安全和可靠性

来自用户或网络的内容都应当视为不可信输入。重点包括：

- SQL 使用参数化查询。
- 不反序列化不可信的 pickle。
- 不用 `eval` 或 `exec` 执行未经验证的输入。
- 文件路径要防止目录穿越。
- 命令执行要避免把用户输入直接拼进 shell。
- 日志不泄露密码、令牌和隐私。
- 上传文件要限制大小、类型和存储位置。

安全不是最后补一层 `try` 就结束，而是从数据进入程序开始设计边界。

## 19. 我现在最容易混淆的几组东西

| 容易混淆 | 检查问题 |
|---|---|
| `f` 和 `f(x)` | 现在手里的是函数，还是调用结果？ |
| `print` 和 `return` | 是显示给人看，还是交给外层继续计算？ |
| `==` 和 `is` | 比较值，还是比较同一个对象？ |
| `append` 和 `+` | 是原地修改，还是生成新列表？ |
| `sorted` 和 `.sort()` | 返回新列表，还是原地排序并返回 `None`？ |
| `range(n)` 和 `range(1, n + 1)` | 起点和右边界分别是什么？ |
| `str` 和 `bytes` | 当前接口需要文本还是二进制？ |
| 可迭代对象和迭代器 | 能不能重新开始遍历，当前状态保存在哪里？ |
| 类属性和实例属性 | 这个值是所有实例共享，还是每个实例一份？ |
| 同步函数和协程函数 | 调用后拿到结果，还是拿到需要调度的协程对象？ |

遇到题目时，我可以先不急着写代码，问自己这几句。很多错误不是不会语法，而是把两个看起来相似的东西当成了一样。

## 20. 一条实际的学习顺序

现在如果从头复习，不准备一次把这篇背完，而是按下面的顺序走：

1. 变量、表达式、条件、循环和函数。
2. 字符串、列表、元组、字典和集合。
3. 作用域、递归、高阶函数和闭包。
4. 文件、异常、模块、包和虚拟环境。
5. 类、特殊方法、数据类和类型提示。
6. 测试、调试、日志、Git 和项目结构。
7. 迭代器、生成器、装饰器、上下文管理器。
8. 数据库、网络、并发、异步和性能。
9. 根据方向选择 Web、数据分析、自动化、机器学习或 AI Infra 的专门库。

每走完一层，最好做一个小东西：命令行记账本、文件搜索工具、待办事项、简单爬虫、日志分析器或带测试的小库。写出一个能运行、能解释、能修改的项目，比把名词抄满一页更能说明真的会了多少。

## 21. 复习时我准备这样检查

今天写完这张地图，感觉“知道很多名词”和“可以独立写出来”还是两回事。之后每次复习，不从头读一遍就结束，准备做四步：

1. 合上文章，凭记忆画出这一层有哪些概念。
2. 手写一个最小例子，不复制粘贴。
3. 故意改一个边界条件，观察报错或结果如何变化。
4. 用一句话说明这个抽象解决了什么问题。

比如学生成器，不只背 `yield`，还要写一个能逐项读取大文件的例子；学装饰器，不只会 `@`，还要能展开成普通赋值；学异步，不只会 `async def`，还要知道协程什么时候真正运行。

这篇先当目录。真正卡住时，再从目录里的小节拆成单独文章。下一次遇到具体题目，也可以把错误过程补回对应的小节里。

## 资料

- [Python 官方教程（中文）](https://docs.python.org/zh-cn/3/tutorial/)
- [Python 标准库](https://docs.python.org/zh-cn/3/library/)
- [Python 语言参考](https://docs.python.org/zh-cn/3/reference/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [上一篇：Python 基础整理](/Lyra-blog/posts/python-basics-review/)
- [CS61A Lecture 6 学习记录](/Lyra-blog/posts/cs61a-lecture-6/)

本文是个人学习路线整理，不是 Python 官方文档的替代品，也没有覆盖每个第三方库的 API。代码示例用于说明概念，具体项目还需要结合版本、平台和官方文档验证。
