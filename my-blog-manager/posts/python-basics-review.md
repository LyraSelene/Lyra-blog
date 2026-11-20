---
title: "Python 基础整理：括号一多，又不知道传进去的是什么了"
date: "2026-11-19 23:40:00"
description: "把目前学到的 Python 基础放在一起，从变量、循环到闭包。易错点先按常见问题整理，写清楚不等于已经会了，之后还要自己试。"
cover: "/images/anon-background.webp"
tags: ["Python", "CS61A", "学习笔记"]
---

## 先把零散的东西放到一起

前面跟着 CS61A 学了函数、循环、环境和高阶函数。单独拿出来看，有些能解释，但几个放到一起，还是要停下来想：这里是函数，还是已经算出来的数？

所以想再整理一篇 Python 笔记。以后忘了可以回来找，也方便合上文章，自己试着写一遍。

这次易错点先按初学时常见的问题整理，不是每个错误都代表我做过，也不是每段示例都已经独立写出来了。前半部分接着之前学的内容，字符串、容器、递归和异常则补一些入门时常会遇到的东西。

Python 还有类、模块、文件读写、生成器等内容，这篇先不往里面塞。先把这些基本操作理顺。

## 变量：名字现在指着什么

```python
x = 3
y = x
x = 5

assert y == 3
```

`y = x` 执行时，先取得右边 `x` 的值 `3`，再让 `y` 绑定到这个值。之后把 `x` 重新绑定为 `5`，`y` 不会跟着变。

赋值每次都是先算右边：

```python
x = 3
x = x + 1
assert x == 4

a, b = 1, 2
a, b = b, a
assert (a, b) == (2, 1)
```

`x = x + 1` 不是数学里的等式。先用旧的 `x` 算出 `4`，再更新左边的绑定。交换变量也是先算出右边的两个值，再绑定左边。

还有，Python 的名字区分大小写，`total` 和 `Total` 是两个名字。括号、冒号、逗号也要用英文输入。看着差不多的中文括号，Python 不会替我当成同一个符号。

## 运算符，不能只记正数的例子

| 写法 | 含义 | 例子 |
|---|---|---|
| `/` | 真除法 | `7 / 2` 是 `3.5` |
| `//` | 向下取整的除法 | `-7 // 2` 是 `-4` |
| `%` | 余数 | `7 % 2` 是 `1` |
| `**` | 乘方 | `2 ** 4` 是 `16` |
| `=` | 赋值 | `x = 3` |
| `==` | 比较相等 | `x == 3` |
| `!=` | 比较不相等 | `x != 3` |

`//` 不是简单把小数部分删掉，负数时尤其容易看错。`-3.5` 向下取整是 `-4`。

乘方也别算成乘法或者加法。遇到不确定的优先级，先加括号写清楚：

```python
assert 2 + 3 * 4 == 14
assert (2 + 3) * 4 == 20
assert -2 ** 2 == -4
assert (-2) ** 2 == 4
```

`-2 ** 2` 相当于 `-(2 ** 2)`。这里多一对括号，意思就变了。

浮点数还要另外留意：

```python
from math import isclose

assert 0.1 + 0.2 != 0.3
assert isclose(0.1 + 0.2, 0.3)
```

有些十进制小数不能用二进制浮点数精确表示。判断计算结果是否足够接近时，可以用 `math.isclose`，容差按具体问题选择。接近零的判断，通常还需要考虑合适的 `abs_tol`。

## 类型和输入：看起来是 3，也可能是字符串

常见的基本类型先记这几个：`int` 是整数，`float` 是浮点数，`bool` 是布尔值，`str` 是字符串，`None` 表示没有值等情况。

```python
text = "3"
assert text + "2" == "32"
assert int(text) + 2 == 5
assert str(3) == "3"
```

字符串的 `+` 是拼接，不是算术加法。`"3" + 2` 会报 `TypeError`。`input()` 返回的也是字符串，想拿它计算，通常要先转换，例如 `int(input())`。

转换也有要求：`int("abc")` 会报 `ValueError`，`int("3.5")` 也不能直接得到整数。类型错误和内容格式不合适，是两种不同的问题。

## 函数：定义、调用和返回分开看

```python
def square(x):
    return x * x

f = square
result = f(3)
assert result == 9
```

执行 `def`，创建函数并绑定名字；调用时，才执行函数体。

这里 `square` 和 `f` 都指向函数，`f(3)` 是调用，调用后得到 `9`。不过返回值也可能是函数，后面还会遇到，所以不能直接记成“有括号就是数字”。

### print 出来了，不代表 return 回去了

```python
def show_double(x):
    print(x * 2)

result = show_double(3)
# 屏幕打印 6
assert result is None
```

这个函数没有显式返回值，最后返回 `None`。内置 `print` 自己的返回值也是 `None`。

要让调用者继续拿结果计算，得把它返回：

```python
def double(x):
    return x * 2

result = double(3) + 1
assert result == 7
```

`return` 还会结束当前函数。写在它后面、同一路径上本来想继续执行的语句，就走不到了。

### 每次调用都有自己的局部参数

```python
x = 10

def add_one(x):
    x = x + 1
    return x

assert add_one(3) == 4
assert x == 10
```

函数里的 `x` 是这次调用的局部名字。把它重新绑定，不会把全局那个 `x` 也改成 `4`。

但之后碰到列表，要再区分“改绑定”和“改对象内容”。这里先别把整数的例子套到所有类型上。

## 条件：有时候返回的并不是 True 或 False

```python
def sign(x):
    if x > 0:
        return "positive"
    elif x == 0:
        return "zero"
    else:
        return "negative"

assert sign(-2) == "negative"
```

`if / elif / else` 从上往下检查，只执行第一个满足条件的分支。冒号和缩进决定代码属于哪一层，不能只看它们在屏幕上挨得近不近。

另一个容易写错的判断是“x 等于 1 或者 2”。`x == 1 or 2` 实际是 `(x == 1) or 2`，不是分别比较两次。

可以写成 `x == 1 or x == 2`，也可以用 `x in (1, 2)`。

### and、or 会短路，还会返回操作数

```python
assert (3 and 5) == 5
assert (0 and 5) == 0
assert (0 or 5) == 5
assert not 0

x = 0
assert (x != 0 and 10 / x > 2) is False
```

`and` 在左边是假值时，不再算右边；`or` 在左边是真值时，不再算右边。所以上面的除法没有执行。

数值 `0`、空字符串、空列表和 `None` 等是假值。但字符串 `"False"` 并不是布尔值 `False`，它是非空字符串，所以是真值。

`and`、`or` 返回的是决定结果的那个操作数，`not` 才会返回布尔值。

## 循环：先说清楚每个变量负责什么

```python
def sum_to(n):
    total, k = 0, 1
    while k <= n:
        total = total + k
        k += 1
    return total

assert sum_to(3) == 6
assert sum_to(0) == 0
```

这里 `k` 是当前项编号，`total` 是已经处理过的那些项的和。最后的 `return` 放在循环外面，否则可能第一轮就返回了。

写之前先看三件事：从什么状态开始，每轮更新什么，什么时候停。少了更新，就可能一直停不下来；把 `<=` 写成 `<`，又可能少算最后一项。

`total` 常常从 `0` 开始，连乘的结果则通常从 `1` 开始。因为 `0 + x` 是 `x`，而 `1 * x` 才是 `x`。不能所有题都统一初始化成零。

### for 和 range，右边界不包含

```python
total = 0
for k in range(1, 4):
    total += k

assert total == 6
assert list(range(3)) == [0, 1, 2]
assert list(range(5, 0, -2)) == [5, 3, 1]
```

`range(1, 4)` 到 `3` 为止。想遍历从 `1` 到 `n`，通常写 `range(1, n + 1)`。`range` 得到的是范围对象，这里用 `list` 只是为了看清其中的值。

`break` 退出当前这一层循环，`continue` 跳过本轮剩下的部分，`return` 则退出整个当前函数。尤其在 `while` 里，如果计数器更新放在 `continue` 后面，那一轮就可能跳过更新。

## 字符串和容器，先补最常用的

这一部分是补充基础，先拿来查阅，不把它算成已经练熟的内容。

| 类型 | 例子 | 先记住什么 |
|---|---|---|
| `str` | `"hello"` | 不可变的文本序列 |
| `list` | `[1, 2, 3]` | 可变序列 |
| `tuple` | `(1, 2)` | 不可变序列，单元素元组要写逗号，如 `(1,)` |
| `dict` | `{"name": "Lyra"}` | 按键查值，键需要可哈希 |
| `set` | `{1, 2, 3}` | 元素去重，不按位置取值 |

空的 `{}` 是字典，空集合要写 `set()`。字典保留插入顺序；集合不保证元素的排列顺序，不要根据一次打印出来的样子写逻辑。

### 索引和切片

```python
text = "python"
assert text[0] == "p"
assert text[-1] == "n"
assert text[1:4] == "yth"
assert text[:2] == "py"
assert text[::-1] == "nohtyp"

assert text.upper() == "PYTHON"
assert text == "python"
```

索引从 `0` 开始；切片同样不包含右边界。越界索引会报 `IndexError`，切片超过范围则会截到可用的部分。

字符串不可变，`upper()` 返回新字符串，原来的 `text` 不会自动变。想保留结果，要接住返回值。

### 列表的 append，又是另一种情况

```python
items = [1, 2]
result = items.append(3)

assert items == [1, 2, 3]
assert result is None
```

`append` 修改原列表，返回 `None`。因此不能写成 `items = items.append(3)`，否则 `items` 最后会绑定到 `None`。

排序也要分清：

```python
items = [3, 1, 2]
ordered = sorted(items)
assert ordered == [1, 2, 3]
assert items == [3, 1, 2]

result = items.sort()
assert items == [1, 2, 3]
assert result is None
```

`sorted` 返回新列表，列表的 `sort` 原地排序并返回 `None`。一个返回新结果，一个改原对象，不能光凭“都是排序”就用同一种写法。

### 两个名字可能指向同一个列表

```python
a = [1, 2]
b = a
b.append(3)
assert a == [1, 2, 3]
assert a is b

c = a.copy()
c.append(4)
assert a == [1, 2, 3]
assert c == [1, 2, 3, 4]
assert a == [1, 2, 3] and a is not c
```

`b = a` 没有复制列表，只是多了一个名字指向同一个对象。`==` 比较值是否相等，`is` 比较是不是同一个对象。普通数值和字符串比较一般用 `==`，判断是否为 `None` 常用 `is None`。

`copy()` 这里只做浅拷贝，嵌套的列表仍然可能共享：

```python
a = [[1], [2]]
b = a.copy()
b[0].append(9)
assert a == [[1, 9], [2]]
```

外面列表换了一个，里面那个 `[1]` 还是同一个。`[[0] * 3] * 2` 也会重复引用同一行，想要两行独立列表可以写 `[[0] * 3 for _ in range(2)]`。

### 字典取值和简单推导式

```python
scores = {"math": 90}
assert scores["math"] == 90
assert scores.get("english", 0) == 0
assert "math" in scores

squares = [x * x for x in range(1, 4)]
assert squares == [1, 4, 9]
```

访问不存在的键，例如 `scores["english"]`，会报 `KeyError`。`get` 可以给默认值；`in` 用在字典上默认检查键，不是值。

列表推导式先写短的。条件和调用套太多时，展开成普通循环，反而更容易检查。

## 作用域：去定义的地方找，不是去调用的人那里找

```python
x = 10

def read_x():
    return x

def caller():
    x = 20
    return read_x()

assert caller() == 10
```

`read_x` 定义在全局，它向外找的是全局环境。`caller` 的局部 `x = 20` 不在这条查找链里。

对目前这些普通嵌套函数，可以先沿着“本次调用的局部环境 → 定义它的外层环境 → 全局 → 内置名字”去查。每次用户定义函数调用都会有新的局部 frame。

还有一个常见问题：函数里如果对某个名字赋值，默认会把它当作局部名字。不能一边想读全局 `x`，一边直接写 `x = x + 1`。局部 `x` 还没有绑定就读取，会报 `UnboundLocalError`。

需要修改全局绑定时有 `global`，修改外层函数中已有的绑定时有 `nonlocal`。但刚开始写题，可以先考虑能不能用参数和返回值把数据传清楚，不必急着靠修改外部名字来解决。

## 高阶函数：把“怎么处理”也当成参数

```python
def summation(n, term):
    total, k = 0, 1
    while k <= n:
        total += term(k)
        k += 1
    return total

def cube(x):
    return x ** 3

assert summation(3, cube) == 36
assert summation(3, lambda k: k * k) == 14
```

高阶函数接收函数，或者返回函数。`summation` 管循环，`term` 管每一项怎么算。换算法时，只替换变化的那一部分。

`lambda k: k * k` 创建一个函数，函数体是表达式，表达式的值就是返回值。它没有额外的 `return`，也不能直接塞一段 `while` 语句进去。

### make_adder：每一对括号做一件事

```python
def make_adder(n):
    def adder(x):
        return x + n
    return adder

add_three = make_adder(3)
assert add_three(4) == 7
assert make_adder(3)(4) == 7
```

`make_adder(3)` 返回函数；再调用这个函数，才得到数字。

```text
make_adder(3) → 创建 adder，定义环境里 n = 3
adder(4)     → 本次调用里 x = 4
             → 计算 x + n，返回 7
```

返回的函数还能访问外层环境，这就是这里的闭包。`return adder` 是交出函数，`return adder(x)` 则要先调用；后者还得保证当时存在可用的 `x`。

### 闭包保留环境，不是把每个值都拍成照片

```python
def make_term():
    p = 2
    term = lambda k: k ** p
    p = 4
    return term

assert make_term()(2) == 16
```

调用 `term` 时才执行 `k ** p`，这时找到的 `p` 已经是 `4`。这也是循环里创建函数时常见的问题：

```python
funcs = [lambda: i for i in range(3)]
assert [f() for f in funcs] == [2, 2, 2]

saved = [lambda i=i: i for i in range(3)]
assert [f() for f in saved] == [0, 1, 2]
```

后一种写法在创建函数时求出默认参数的值，调用时没有提供参数，就用各自的默认值。

但默认参数也有另外一个坑：默认值是在执行函数定义时求值，不是每次调用都重新创建。默认列表会在多次调用之间复用。需要每次新建列表，可以这样写：

```python
def collect(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items

assert collect(1) == [1]
assert collect(2) == [2]
```

## 组合、重复调用，别又写回累加

```python
def compose1(f, g):
    def h(x):
        return f(g(x))
    return h

h = compose1(lambda x: x + 1, lambda x: x * 2)
assert h(4) == 9
```

先调用里面的 `g(4)`，得到 `8`，再调用 `f(8)`，得到 `9`。这个顺序不能颠倒。

重复调用也是把上一次结果继续交进去。前一篇停在 `repeat` 的填空，这里把参考写法放下，回头仍然要遮住再写：

```python
def repeat(f, n):
    def g(x):
        i = 0
        while i < n:
            x = f(x)
            i += 1
        return x
    return g

add_six = repeat(lambda x: x + 2, 3)
assert add_six(1) == 7
assert add_six(1) == 7
assert repeat(lambda x: x + 2, 0)(1) == 1
```

假设 `n` 是非负整数。`n` 是次数，`i` 是已经执行了几次，`x` 是当前值。`x = f(x)` 用新结果替换当前值，没有额外累加一次。

`i = 0` 放在 `g` 里面，每次调用都从头数。重复零次时，循环不执行，直接返回原输入。一般的 `f` 可能打印或修改外部状态，所以不能据此说所有返回函数多次调用都会得到相同效果。

## Currying 和装饰器，先展开成普通调用

### 连续传两个参数

```python
def curry2(f):
    def g(x):
        def h(y):
            return f(x, y)
        return h
    return g

def multiply(x, y):
    return x * y

assert curry2(multiply)(3)(4) == 12
```

三个调用分开看：`curry2(multiply)` 返回 `g`，`g(3)` 返回记着 `x = 3` 的 `h`，`h(4)` 才算 `multiply(3, 4)`。

这是把一个双参数调用变成两次单参数调用。括号多的时候，就先给中间结果起名字，不用逼自己一眼看完。

### @trace 是什么时候做的事

```python
def trace(fn):
    def wrapped(x):
        print("before")
        return fn(x)
    return wrapped

@trace
def double(x):
    return x * 2

result = double(5)
# 屏幕打印 before
assert result == 10
```

这里的装饰相当于在定义原函数后执行 `double = trace(double)`。包装发生在执行定义时，`before` 则是在调用包装后的函数时才打印。

这个示例只处理单个位置参数。实际写通用装饰器还会遇到 `*args`、`**kwargs` 和 `functools.wraps`，先记作之后的内容。

## 递归：先写最小情况，再缩小问题

这部分先补一个入门例子，不往复杂题跳：

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

assert factorial(0) == 1
assert factorial(3) == 6
```

假设输入是非负整数。`factorial(3)` 先等 `factorial(2)`，后者等 `factorial(1)`，直到 `factorial(0)` 返回 `1`，再一层层返回。

```text
factorial(0) → 1
factorial(1) → 1 * 1 = 1
factorial(2) → 2 * 1 = 2
factorial(3) → 3 * 2 = 6
```

写的时候看两件事：有没有不用继续调用的基本情况，每次有没有朝基本情况缩小。这个例子传负数就不会正常走到 `0`；输入太大也可能超过 Python 的递归深度限制。

递归调用的结果也要接住。只写 `factorial(n - 1)` 却没有把返回值用于计算，不会自动帮外层拼出答案。

## 报错时，先看看它到底在说什么

| 错误 | 先检查哪里 |
|---|---|
| `SyntaxError` | 括号、冒号、关键字，以及提示行附近的语法 |
| `IndentationError` | 缩进层级，是否混用 Tab 和空格 |
| `NameError` | 名字拼写，是否已经定义，是否在可见环境里 |
| `UnboundLocalError` | 是否在函数里给名字赋值，却先读取了它 |
| `TypeError` | 类型是否支持该操作，函数实参数量是否合适 |
| `ValueError` | 类型可以，但值的内容或范围不合要求 |
| `IndexError` | 序列索引是否越界 |
| `KeyError` | 字典里是否有这个键 |
| `ZeroDivisionError` | 除数是否为零 |
| `RecursionError` | 基本情况和递归缩小步骤，或调用是否太深 |

先读报错最后一行的类型和说明，再沿 traceback 找到自己写的那一行。语法错误提示的位置不一定就是漏东西的位置，也要看前一行是不是少了括号。

需要处理预期会发生的错误时，可以用 `try / except`：

```python
def parse_count(text):
    try:
        return int(text)
    except ValueError:
        return None

assert parse_count("12") == 12
assert parse_count("abc") is None
```

这里只处理字符串不能转成整数的情况。不要为了让红字消失，就用一个很大的 `except` 把所有问题藏住。

`assert` 适合在学习时核对预期。不过 Python 优化模式可以关闭断言，正式程序里必须执行的输入检查，不能只依赖它。

## 下次复习，不从头读一遍就算结束

文章写到这里，容易又产生“这些好像都见过”的感觉。还是留几件具体的事，合上笔记做：

1. 最基础的：写一个函数，接收数字，返回平方。再写一个只打印平方的版本，说清两个返回值。
2. 循环：自己写 `sum_to`，检查 `n = 0`、`1`、`3`，解释为什么 `return` 放在循环外。
3. 容器：画出 `b = a` 和 `b = a.copy()` 的指向，再预测嵌套列表被修改时会怎样。
4. 高阶函数：不看上面重写 `make_adder`，说明两次调用分别传什么、返回什么。
5. 综合：重写 `repeat`，检查零次和三次，再试同一个返回函数调用两次。

如果这些还写不出来，就回去看对应那一小段，弄清后再遮住重写。不用每次都从变量定义开始，把整篇重新读完。

先留这份基础笔记。之后真的在题里遇到新的错误，再把具体过程补进来；现在列出来的常见问题，先当作检查方向。

## 资料和之前的笔记

- [Python 官方教程（中文）](https://docs.python.org/zh-cn/3/tutorial/)
- [Python 标准类型](https://docs.python.org/zh-cn/3/library/stdtypes.html)
- [Composing Programs：Higher-Order Functions](https://composingprograms.com/3ed/higher-order-functions/)
- [CS61A 前五讲笔记](/Lyra-blog/posts/cs61a-lectures-1-5/)
- [CS61A Lecture 6 学习记录](/Lyra-blog/posts/cs61a-lecture-6/)

本文是个人学习整理，不是 Python 或 CS61A 的完整教程。`summation`、`make_adder`、函数组合和 Currying 等示例参考 John DeNero 的 Composing Programs，并作简化改写；教材采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可，本篇文字与示例的整理改编亦按相同许可分享。站点主题、图片等其他资源不包含在本篇许可说明中。
