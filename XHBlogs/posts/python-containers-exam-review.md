---
title: "Python 数据容器练习复盘：写过的 strip，还是忘了接住返回值"
date: "2026-12-03"
description: "选择题全对，换成代码还是会卡。把这次数据容器试卷的原答案、错因和正确解析放在一起，分清返回值、原地修改和函数调用，再补上三道没有写出的题。"
cover: "/images/anon-background.webp"
tags: ["Python", "学习笔记", "错题复盘"]
---

## 笔记写过了，做题还是没有接住

前面整理过[Python 基础](/Lyra-blog/posts/python-basics-review/)，也画过[知识地图](/Lyra-blog/posts/python-complete-roadmap/)。里面写着字符串不可变、函数名和函数调用要分开看，但换一份数据容器练习，还是在这些地方出错。

这次试卷一共14题，100分。选择题是10分，后面的代码阅读、调试和编程一共90分。我的结果是选择题10分，主观题19分，总分29分。第12—14题没有写，占了50分；已经作答的主观题是19/40分。

所以先把具体错在哪里留下。能选对容器，不代表已经能把几个容器和函数放在一起写；能算出输出，也不代表把原因讲清楚了。

下面的原答案来自这次实际提交。第12—14题标为未作答，后面的解法是补学参考，没有算进这次成绩。题目、批改和参考代码由 AI 辅助整理，不能把参考代码当成我已经独立写出的内容。

## 先看这次分数落在哪里

这次按理解和逻辑评分，输出中的单、双引号记法和逗号后空格没有单独扣分。不过正式写完整输出时，仍然要区分 `print` 和 `repr`。

| 题号 | 内容 | 得分 | 这次暴露的问题 |
|---|---|---:|---|
| 1—5 | 容器、元组、range、函数传参 | 10/10 | 选择正确，还需要通过代码验证 |
| 6 | 字符串清洗 | 3/5 | 结果写对，没有说清第一次为什么没生效 |
| 7 | 多返回值与解包 | 3/5 | 列表和类型正确，缺少打包、解包的解释 |
| 8 | 函数对象、调用和 None | 2/5 | 把函数返回、打印输出和列表元素混在一起 |
| 9 | 回调执行顺序 | 3/5 | 顺序正确，没有解释返回值经过哪两层 |
| 10 | 原地清空列表 | 1/10 | strip 没有赋值，count 方法用错，移动了 backup |
| 11 | 分类分支 | 7/10 | 函数和边界正确，漏写原代码错因 |
| 12 | 倒序复制嵌套列表 | 0/15 | 未作答 |
| 13 | 重复检查与字典计数 | 0/15 | 未作答 |
| 14 | 社团报名推荐系统 | 0/20 | 未作答 |

这些分数包括按评分点给出的部分分，例如第10题保留了 `while` 配合 `pop()` 的方向分，并不表示那段代码已经能运行。

## 第1—5题：选对了，也留下一句原因

| 题号 | 题目要判断什么 | 正确答案 | 原因 |
|---|---|---|---|
| 1 | 按姓名、分数等字段取学生信息 | C，dict | 字典通过键关联值，字段名称可以作为键 |
| 2 | set 的正确用途 | C，去重 | 元素不重复，不支持按索引取值，也不保证原始输入顺序 |
| 3 | 元组中修改列表、读取元素、重新赋值哪一个报错 | C，给 info[0] 重新赋值 | 元组不能替换元素，但其中引用的列表内部仍然可以修改 |
| 4 | range(4, -1, -1) 的范围 | A，4、3、2、1、0 | 包含起点，不包含终点，每次减1 |
| 5 | 把 make_report 交给另一个函数稍后调用 | B，make_report | 不加括号是函数对象；加括号会立即调用 |

第3题尤其不能只记“元组不能修改”这句话：

```python
info = ("机器人社", ["编程", "机械"])
info[1].append("电子")
assert info[1] == ["编程", "机械", "电子"]

try:
    info[0] = "人工智能社"
except TypeError:
    pass
else:
    raise AssertionError("元组的元素位置不能重新赋值")
```

第一处改的是列表内部，第二处想换掉元组的第0个元素。操作的对象不同。

## 第6题：第一次也调用了 strip

题目代码：

```python
student = {"姓名": "  小林  "}
name = student["姓名"]
name.strip()

print(repr(student["姓名"]))
student["姓名"] = name.strip()
print(repr(student["姓名"]))
```

**我的原答案：**

```text
"  小林  "
"小林"
第一次没有清楚字符串空格
第二次用strip清除了字符串空格
```

**得分：3/5。错因是解释没有落到赋值上。** 两次其实都调用了 `strip()`。第一次产生了一个去掉首尾空白的新字符串，但没有接住；第二次把结果放回了学生字典。

`name` 也没有因为调用 `name.strip()` 自动改变。字符串不可变，方法不会把原来的字符串就地擦掉几个字符。

**正确输出：**

```text
'  小林  '
'小林'
```

**正确解析：** `strip()` 返回新字符串，想保留处理结果，需要赋值。这里需要更新的是 `student["姓名"]`。

```python
student = {"姓名": "  小林  "}
name = student["姓名"]
cleaned_name = name.strip()

assert name == "  小林  "
assert student["姓名"] == "  小林  "
assert cleaned_name == "小林"

student["姓名"] = cleaned_name
assert student["姓名"] == "小林"
```

`strip()` 处理的是首尾空白，不会顺带删除字符串中间的空格。这和前一篇里 `upper()` 返回新字符串是同一类问题。

## 第7题：多返回值先打包，再解包

题目代码：

```python
def analyze(numbers):
    high = []
    low = []
    for number in numbers:
        if number >= 60:
            high.append(number)
        else:
            low.append(number)
    return high, low

passed, failed = analyze([59, 60, 85])
print(passed)
print(failed)
print(type(analyze([])))
```

**我的原答案：**

```text
[60,85]
[59]
tuple
```

**得分：3/5。** 两个列表正确，也识别出了元组类型。但题目还要求说明对象类型和接收过程，这部分没有展开。

**正确输出：**

```text
[60, 85]
[59]
<class 'tuple'>
```

**正确解析：** `return high, low` 将两个列表打包成一个元组；左边的两个变量再分别接收这个元组的两个元素。

空输入并不意味着函数没有返回值。两个列表都为空，函数仍然返回 `([], [])`。

```python
def analyze(numbers):
    high, low = [], []
    for number in numbers:
        if number >= 60:
            high.append(number)
        else:
            low.append(number)
    return high, low

result = analyze([59, 60, 85])
assert isinstance(result, tuple)
assert result == ([60, 85], [59])

passed, failed = result
assert passed == [60, 85]
assert failed == [59]
assert analyze([]) == ([], [])
```

这里返回的对象是元组，里面装的对象是列表。两层类型要分开说。

## 第8题：创建列表时，括号里的调用已经发生了

题目代码：

```python
def work():
    print("执行任务")
    return 7

items = [work, work(), print("初始化")]
print(items[0] is work)
print(items[1], items[2])
```

**我的原答案：**

```text
work is work
执行任务
7
"初始化"
None
```

**得分：2/5。** 认出了几个会出现的值和文字，但顺序不对，也把返回值单独当成一行输出，没有说明三个列表元素分别是什么。

**正确输出：**

```text
执行任务
初始化
True
7 None
```

**错因：把“求出一个值”和“把值打印出来”混在了一起。** `return 7` 把 `7` 交给调用者，不会自己再打印一行 `7`。同样，`is` 表达式被计算后得到布尔值，`print` 打印的是 `True`，不是把表达式原样抄出来。

**正确解析：** 创建列表时，从左到右计算三个元素表达式。

| 表达式 | 当时做了什么 | 最后存进列表的对象 |
|---|---|---|
| work | 找到函数对象，不调用 | work 函数本身 |
| work() | 调用函数，先打印，再返回 | 整数7 |
| print("初始化") | 打印文字，返回 None | None |

等列表创建完，再执行后面两个 `print`。`items[0]` 和 `work` 是同一个函数对象，所以是 `True`；最后一个 `print` 接收两个参数，用空格分隔，在同一行输出 `7 None`。

这次最需要记住的，不是某一题的四行答案，而是每看到一个表达式就问：它会执行什么动作，最后求出什么值？

## 第9题：顺序写对了，返回的两层还要补上

题目代码：

```python
def run_after(func):
    print("准备")
    result = func()
    print("结束")
    return result

def calculate():
    print("计算")
    return "分析完成"

result = run_after(calculate)
print(result)
```

**我的原答案：**

```text
"准备"
"计算"
"结束"
"分析完成"
```

**得分：3/5。** 输出顺序正确，漏了返回值传递的解释。实际 `print` 的输出没有外面的引号。

**正确解析：** 调用 `run_after(calculate)` 时，传入的是函数对象。进入函数后，`func` 指向 `calculate`，执行到 `func()` 才调用它。

```text
calculate()
    返回 "分析完成"
        ↓
run_after 里面的 result 接收这个字符串
    再通过 return result 返回
        ↓
最外层的 result 接收字符串
    最后 print(result)
```

内外都叫 `result`，但属于不同环境。也不能省掉外层的 `return result`：那样虽然还能打印“准备、计算、结束”，最外层拿到的却会是 `None`。

这和[Lecture 6 的笔记](/Lyra-blog/posts/cs61a-lecture-6/)里区分“传函数”与“传调用结果”接得上。知道传入什么之后，还得跟着返回值走回来。

## 第10题：count 不是长度，strip 还是没有保存

题目要求清洗姓名，并原地清空 `tasks`。`backup` 在删除前就与 `tasks` 指向同一个列表，清空后也应该看到空列表。必须使用 `while`，不能用 `clear()`，也不能用 `tasks = []` 替换列表。

**我的原代码：**

```python
student = {"姓名": "  小林  "}
tasks = ["查询社团", "填写资料", "提交报名", "确认结果"]

student["姓名"].strip()

while tasks.count():
    tasks.pop()
backup = tasks

print(student["姓名"])
print(tasks)
print(backup)
```

**得分：1/10。** `while` 配合 `pop()` 的方向有了，但这段代码运行到条件判断就会报 `TypeError`。

**错因一：姓名处理没有接住返回值。** 和第6题一样，只调用 `strip()` 不会更新字典里的姓名。

**错因二：把 count 当成 len。** `tasks.count(x)` 数的是元素 `x` 出现几次，需要给它一个参数。`len(tasks)` 才是列表里一共有多少元素。无参数调用 `tasks.count()` 不是在判断列表是否为空。

**错因三：把 backup 移到了删除之后。** 原题想验证两个名字是否一直指着同一个对象。在删除后再赋值，只能看到最后把同一列表交给两个名字，不能验证原先那个别名是否观察到了修改。

另外，原题的 `for task in tasks: tasks.remove(task)` 也不可靠。删除会让后面元素向前移动，而遍历继续前进，可能跳过元素。

**正确写法：**

```python
student = {"姓名": "  小林  "}
tasks = ["查询社团", "填写资料", "提交报名", "确认结果"]
backup = tasks

student["姓名"] = student["姓名"].strip()

while tasks:
    tasks.pop()

assert student["姓名"] == "小林"
assert tasks == []
assert backup == []
assert tasks is backup

print(student["姓名"])
print(tasks)
print(backup)
```

`while tasks` 利用了列表的真值：非空列表为真，空列表为假。写成 `while len(tasks) > 0` 也正确。

这里从末尾 `pop()` 没问题，不必一定删除第0项。每轮修改的都是同一个列表，`backup` 才能跟着看到变化；重新写 `tasks = []` 则会换一个对象。

## 第11题：代码改对了，原来的错因要说出来

规则是：达到门槛为“稳妥”；未达到但最多差10分为“冲刺”；其余“暂不推荐”。原代码先判断 `score >= threshold - 10`，再判断 `score >= threshold`。

**我的修正代码：**

```python
def classify(score, threshold):
    if score >= threshold:
        return "稳妥"
    elif score >= threshold - 10:
        return "冲刺"
    else:
        return "暂不推荐"
```

我还写了三组结果：80是稳妥，70是冲刺，69是暂不推荐。门槛为80时，这三组都正确。

**得分：7/10。** 分支修正4分，边界验证3分；漏了条件重叠与分支顺序的解释，扣3分。

**正确解析：** `if / elif / else` 从上往下，只执行第一个满足条件的分支。已经达到80的分数，也一定达到70。如果先检查宽泛的 `score >= 70`，80也会提前进入“冲刺”，后面的稳妥分支就走不到了。

```python
def classify(score, threshold):
    if score >= threshold:
        return "稳妥"
    elif score >= threshold - 10:
        return "冲刺"
    else:
        return "暂不推荐"

assert classify(80, 80) == "稳妥"
assert classify(70, 80) == "冲刺"
assert classify(69, 80) == "暂不推荐"
```

顺序修正后，进入 `elif` 时已经知道分数小于门槛，不用再重复写一次上界。

## 第12题未作答：外层倒序，子列表也单独倒序

这一题没有提交解法，记0/15分。要求用 `for` 和 `range()` 倒序复制外层和一层子列表，不能修改原数据，也不能用切片倒序、`reverse()` 或 `reversed()`。

**卡点整理：** 需要同时记住两个层次：外面正在取哪一个元素；这个元素如果是列表，里面又该按什么顺序复制。不能把整个子列表当成一个普通数字，也不能把它直接摊平成外层元素。

**补学参考：**

```python
def reverse_nested(data):
    result = []
    for i in range(len(data) - 1, -1, -1):
        item = data[i]
        if isinstance(item, list):
            child = []
            for j in range(len(item) - 1, -1, -1):
                child.append(item[j])
            result.append(child)
        else:
            result.append(item)
    return result

data = ["Python", [2, 4, 6], 100, [], ["编程", "机械"]]
result = reverse_nested(data)

assert result == [["机械", "编程"], [], 100, [6, 4, 2], "Python"]
assert data == ["Python", [2, 4, 6], 100, [], ["编程", "机械"]]
assert result is not data
assert result[0] is not data[4]
assert result[3] is not data[1]
assert reverse_nested([]) == []
```

`len(data) - 1` 是最后一个索引，终点 `-1` 不包含在范围内，因此能走到索引0。子列表要重新建一个 `child`，再把整个 `child` 作为一个元素 `append` 到外层。

这题只要求一层子列表，以上代码也只处理这一层；如果以后输入里还有更深嵌套，需要另外扩展，不能直接当成任意层的深拷贝。

## 第13题未作答：出现过、重复过、出现次数是三件事

这一题记0/15分。输入是社团名称与报名方向列表，需要返回重复社团名称的集合，以及各方向出现次数的字典。

**卡点整理：** 一个集合适合记录出现过什么，但不能保存“出现几次”。只做去重，会把计数需要的信息丢掉。

**补学参考：**

```python
def summarize_registrations(registrations):
    seen = set()
    duplicates = set()
    counts = {}

    for club, directions in registrations:
        if club in seen:
            duplicates.add(club)
        seen.add(club)

        for direction in directions:
            if direction not in counts:
                counts[direction] = 0
            counts[direction] += 1

    return duplicates, counts

registrations = [
    ["机器人社", ["编程", "机械"]],
    ["游戏开发社", ["编程", "美术"]],
    ["机器人社", ["电子", "编程"]],
    ["摄影社", ["摄影"]],
]

duplicates, counts = summarize_registrations(registrations)
assert duplicates == {"机器人社"}
assert counts == {"编程": 3, "机械": 1, "美术": 1, "电子": 1, "摄影": 1}
assert summarize_registrations([]) == (set(), {})
assert summarize_registrations([
    ["A", ["编程", "编程"]], ["A", []], ["A", []]
]) == ({"A"}, {"编程": 2})
```

`seen` 记录出现过的名称，`duplicates` 记录再次出现的名称。即使同一社团出现三次，重复集合里也只保存一次。

方向按每次出现累计，同一条报名记录里写了两次“编程”，也要算两次。这里不能先把方向转换成集合再数。

## 第14题未作答：先分开算，再把结果交给报告

综合题记0/20分。把姓名清洗、兴趣去重、分数分类、兴趣推荐和回调组合到一个程序里，每部分4分。

**卡点整理：** 不能一开始就把所有逻辑堆进一个函数。先约定各函数收到什么、返回什么，再组合调用。

| 函数 | 接收什么 | 返回什么 |
|---|---|---|
| analyze_clubs | 学生、全部社团 | 冲刺、稳妥、暂不推荐三个列表 |
| recommend_clubs | 学生、兴趣映射 | 不重复的兴趣推荐社团列表 |
| create_report | 学生和前面的结果 | 报告字符串 |
| final_analysis | 无参数 | 调用前面函数后得到的报告 |
| run_after_progress | 一个无参数函数 | 进度完成后调用该函数得到的返回值 |

**补学参考，下面整段可以独立运行：**

```python
student = {
    "姓名": "  小周  ",
    "能力分": 78,
    "兴趣": ["编程", "机器人", "编程", "摄影"],
}
clubs = (
    ("算法社", 85),
    ("机器人社", 78),
    ("摄影社", 60),
    ("科研社", 90),
)
interest_map = {
    "编程": ["算法社", "机器人社"],
    "机器人": ["机器人社"],
    "摄影": ["摄影社"],
}

student["姓名"] = student["姓名"].strip()
student["兴趣"] = list(set(student["兴趣"]))

def analyze_clubs(student, clubs):
    challenge, safe, not_recommended = [], [], []
    score = student["能力分"]
    for name, threshold in clubs:
        if score >= threshold:
            safe.append(name)
        elif score >= threshold - 10:
            challenge.append(name)
        else:
            not_recommended.append(name)
    return challenge, safe, not_recommended

def recommend_clubs(student, interest_map):
    recommended = set()
    for interest in student["兴趣"]:
        if interest in interest_map:
            for club in interest_map[interest]:
                recommended.add(club)
    return list(recommended)

def create_report(student, challenge, safe, not_recommended, recommended):
    lines = [
        "社团报名报告",
        f"姓名：{student['姓名']}",
        f"能力分：{student['能力分']}",
        "兴趣：" + ("、".join(student["兴趣"]) or "暂无"),
    ]
    for title, names in (
        ("兴趣推荐", recommended),
        ("冲刺", challenge),
        ("稳妥", safe),
        ("暂不推荐", not_recommended),
    ):
        lines.append(title + "：" + ("、".join(names) or "暂无"))
    lines.append("愿你找到热爱的社团！")
    return "\n".join(lines)

def final_analysis():
    challenge, safe, not_recommended = analyze_clubs(student, clubs)
    recommended = recommend_clubs(student, interest_map)
    return create_report(student, challenge, safe, not_recommended, recommended)

def run_after_progress(func):
    for percent in (0, 50, 100):
        print(f"{percent}%")
    return func()

result = run_after_progress(final_analysis)
print(result)

assert student["姓名"] == "小周"
assert analyze_clubs(student, clubs) == (
    ["算法社"], ["机器人社", "摄影社"], ["科研社"]
)
assert set(recommend_clubs(student, interest_map)) == {
    "算法社", "机器人社", "摄影社"
}
assert isinstance(result, str)
```

**正确解析：** 兴趣匹配和能力分类分别计算。“算法社”可以既是兴趣推荐，又在能力分类中属于冲刺；这两个结果没有互相覆盖。集合负责去重，展示顺序可能变化，不能因为顺序不同就判断程序错了。

`run_after_progress(final_analysis)` 传的是函数，等进度打印完才调用。`final_analysis()` 返回报告，外层还要 `return func()`，报告才能继续交给最外面的 `result`。

题目说要五个函数，实际列出了六个函数名。这里按列出的职责全部实现，没有为了凑数量省掉回调包装函数。

## 这次先补哪几块

前面的基础笔记写过一句“一个返回新结果，一个改原对象”。这次在 `strip` 和列表清空里又碰到了，需要把方法的行为一起记，而不是只记名字。

| 操作 | 原对象是否改变 | 返回什么 |
|---|---|---|
| text.strip() | 原字符串不变 | 去掉首尾空白的新字符串结果 |
| items.append(x) | 原列表改变 | None |
| items.pop() | 非空原列表减少一个元素 | 被删除的元素 |
| items.count(x) | 不改变列表 | x 出现的次数 |
| len(items) | 不改变列表 | 元素个数 |
| print(value) | 向输出流写文字 | None |

下一轮练习先按这个顺序来：

1. 遮住第8题答案，逐行写“现在执行了什么、最后得到什么值”。
2. 重写第10题，先保留 `backup = tasks`，再验证两个名字是不是同一个对象。
3. 把第12题拆成外层倒序、子列表倒序两步，不急着合在一起。
4. 做第13题时先给每个容器说一句职责，再开始循环。
5. 最后再组合第14题，检查每个需要返回结果的函数有没有真正写 `return`。

未作答只能说明这次没有提交解法，不能替自己编一个具体错法。参考代码现在已经放下了，下一次需要重新写出来，才算多了一份独立完成的证据。
