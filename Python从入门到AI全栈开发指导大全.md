# Python 从入门到 AI 全栈开发指导大全

> 🎯 适用人群：零基础到进阶开发者 | 最后更新：2026年5月
>
> 这份指南不仅仅是"代码大全"，更是一张从 Python 新手到 AI 全栈工程师的完整地图。
> 每一个模块都配有**经济金融方向的实战例题**，让你在学习技术的同时，积累行业认知。
> 请记住：编程语言只是工具，真正值钱的是**用工具解决实际问题的能力**。

---

## 为什么选择 Python + AI 全栈这条路？

```
传统程序员之路：Java/Spring → 后端业务 → 重复 CRUD → 成长天花板
AI 全栈之路：      Python → 数据/ML → AI 产品 → 复合型人才 → 持续增值

两者的本质区别在于：
- 传统路线解决的是"怎么存、怎么查、怎么展示"
- AI 路线解决的是"怎么理解、怎么预测、怎么决策"
- 后者直接创造商业价值，天然更贴近业务核心
```

**这份指南的独特之处：**

1. **不只是堆代码** — 每个知识点都解释了"为什么这么写"以及"什么时候用"
2. **经济金融方向全覆盖** — 从复利计算到量化策略，从信用评分到智能投顾
3. **例题驱动** — 12个阶段共 30+ 道完整例题，全部可以运行
4. **工业级视角** — 代码不是玩具，是可直接用于项目的模块

---

## 目录

1. [第一阶段：Python 基础](#1)
2. [第二阶段：Python 进阶](#2)
3. [第三阶段：数据库与存储](#3)
4. [第四阶段：Web 前端基础](#4)
5. [第五阶段：Web 后端开发](#5)
6. [第六阶段：数据分析与可视化](#6)
7. [第七阶段：机器学习入门](#7)
8. [第八阶段：深度学习](#8)
9. [第九阶段：计算机视觉](#9)
10. [第十阶段：自然语言处理与大模型](#10)
11. [第十一阶段：AI 全栈项目实战](#11)
12. [第十二阶段：部署与 MLOps](#12)
13. [学习路线图与资源推荐](#13)

---

## <a id="1"></a>第一阶段：Python 基础

### 1.1 环境搭建

```bash
# Windows: 从 python.org 下载安装包，勾选 "Add Python to PATH"
# Mac: brew install python@3.12
# Linux: sudo apt install python3.12

# 验证安装
python --version
pip --version
```

**IDE 推荐：**
- **VS Code** — 免费、轻量、插件丰富（首选推荐）
- **PyCharm Professional** — 功能最全，学生可免费申请
- **Jupyter Notebook / JupyterLab** — 适合数据探索和学习

### 1.2 Python 基础语法

```python
# ---- 变量与数据类型 ----
name: str = "张三"
age: int = 25
height: float = 1.75
is_student: bool = True

# ---- 字符串操作 ----
s = "Hello, Python"
print(s.upper())        # HELLO, PYTHON
print(s.split(","))     # ['Hello', ' Python']
print(f"{name}今年{age}岁")  # f-string 格式化

# ---- 列表 / 元组 / 字典 / 集合 ----
nums: list = [1, 2, 3, 4, 5]
nums.append(6)                 # [1,2,3,4,5,6]
sliced = nums[1:4]             # [2,3,4]
comprehension = [x**2 for x in nums if x % 2 == 0]  # [4,16,36]

point: tuple = (3, 4)          # 不可变
x, y = point                   # 解包

user: dict = {"name": "张三", "age": 25}
user["email"] = "zhangsan@example.com"

a_set: set = {1, 2, 3}
b_set: set = {3, 4, 5}
print(a_set & b_set)           # {3} 交集
```

### 1.3 控制流

```python
# ---- 条件判断 ----
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "D"

# ---- 循环 ----
# for 循环
for i, value in enumerate(["a", "b", "c"]):
    print(f"{i}: {value}")

# while 循环
count = 0
while count < 5:
    print(count)
    count += 1

# break / continue
for num in range(10):
    if num == 3:
        continue  # 跳过3
    if num == 7:
        break     # 到7停止
    print(num)

# match-case (Python 3.10+)
match score:
    case s if s >= 90:
        print("优秀")
    case s if s >= 80:
        print("良好")
    case _:
        print("继续努力")
```

### 1.4 函数

```python
# ---- 基础函数 ----
def greet(name: str, greeting: str = "你好") -> str:
    """返回问候语"""
    return f"{greeting}，{name}！"

# 调用
print(greet("张三"))
print(greet("李四", greeting="早上好"))

# ---- 可变参数 ----
def sum_all(*args: int) -> int:
    return sum(args)

print(sum_all(1, 2, 3, 4, 5))  # 15

def print_info(**kwargs) -> None:
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="张三", age=25, city="北京")

# ---- lambda 表达式 ----
square = lambda x: x ** 2
students = [("张三", 85), ("李四", 92)]
students.sort(key=lambda s: s[1], reverse=True)  # 按成绩降序

# ---- 装饰器概念（预热） ----
def timer(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} 执行耗时: {time.time() - start:.4f}s")
        return result
    return wrapper

@timer
def slow_function():
    import time
    time.sleep(1)
    return "done"
```

### 1.5 面向对象编程（OOP）

```python
# ---- 类与对象 ----
class Animal:
    # 类属性
    kingdom: str = "Animalia"

    def __init__(self, name: str, age: int):
        # 实例属性
        self.name = name
        self.age = age

    def speak(self) -> str:
        return f"{self.name} 发出声音"

# ---- 继承 ----
class Dog(Animal):
    def __init__(self, name: str, age: int, breed: str):
        super().__init__(name, age)   # 调用父类构造
        self.breed = breed

    def speak(self) -> str:           # 方法重写
        return f"{self.name} 汪汪叫！"

    def __str__(self) -> str:         # 魔术方法
        return f"Dog(name={self.name}, breed={self.breed})"

# 多态
def make_sound(animal: Animal):
    print(animal.speak())

dog = Dog("旺财", 3, "金毛")
make_sound(dog)  # 旺财 汪汪叫！

# ---- @property 装饰器 ----
class Circle:
    def __init__(self, radius: float):
        self._radius = radius

    @property
    def radius(self) -> float:
        return self._radius

    @radius.setter
    def radius(self, value: float):
        if value < 0:
            raise ValueError("半径不能为负")
        self._radius = value

    @property
    def area(self) -> float:
        import math
        return math.pi * self._radius ** 2
```

### 1.6 文件与异常处理

```python
# ---- 文件读写 ----
# 写入
with open("data.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")

# 读取
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
    lines = f.readlines()  # 注意：已经读到末尾，需重新打开

# JSON 操作
import json

data = {"name": "张三", "skills": ["Python", "AI"]}
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("data.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)
    print(loaded["name"])  # 张三

# ---- 异常处理 ----
try:
    result = 10 / 0
except ZeroDivisionError:
    print("不能除以零！")
except (TypeError, ValueError) as e:
    print(f"类型或取值错误: {e}")
else:
    print(f"计算成功: {result}")  # 无异常时执行
finally:
    print("清理资源")              # 始终执行

# 自定义异常
class ValidationError(Exception):
    """数据校验异常"""
    pass

def validate_age(age: int):
    if age < 0 or age > 150:
        raise ValidationError(f"无效的年龄: {age}")
```

### 1.7 虚拟环境与包管理

```bash
# 创建虚拟环境
python -m venv venv

# 激活
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate

# 安装包
pip install requests numpy pandas

# 生成依赖文件
pip freeze > requirements.txt

# 从依赖文件安装
pip install -r requirements.txt

# 推荐使用 uv (更快的包管理器)
# pip install uv
# uv pip install requests numpy pandas
```

### 🎯 第一阶段检验标准

- [ ] 能用 Python 写一个命令行计算器
- [ ] 理解列表推导式并能灵活运用
- [ ] 能用类和继承设计一个简单的面向对象系统
- [ ] 掌握异常处理和文件读写
- [ ] 会用虚拟环境隔离项目依赖

---

### 📝 经济方向例题 — 第一阶段

> 将 Python 基础应用于经济场景，每道题都包含完整答案。

**例题 1-1：复利计算器**

```python
"""
问题：编写一个函数，计算复利终值。
已知：本金 P=10000, 年利率 r=5%, 每年计息 n=4次, 投资 t=10年
公式：FV = P × (1 + r/n)^(n×t)

额外要求：分别计算按年/按季/按月/连续复利的结果。
"""
import math

def compound_interest(principal: float, annual_rate: float, years: int, compounding_per_year: int = 1) -> float:
    """计算复利终值"""
    r = annual_rate / 100  # 转换为小数
    fv = principal * (1 + r / compounding_per_year) ** (compounding_per_year * years)
    return round(fv, 2)

def continuous_compound(principal: float, annual_rate: float, years: int) -> float:
    """连续复利：FV = P × e^(r×t)"""
    r = annual_rate / 100
    return round(principal * math.exp(r * years), 2)

# 主程序
P, r, t = 10000, 5, 10
frequencies = [
    ("按年", 1),
    ("按半年", 2),
    ("按季", 4),
    ("按月", 12),
    ("按日", 365),
]

print(f"本金: ¥{P:,} | 年利率: {r}% | 期限: {t}年")
print("-" * 50)
for name, freq in frequencies:
    fv = compound_interest(P, r, t, freq)
    print(f"{name}复利终值: ¥{fv:,.2f}  收益: ¥{fv - P:,.2f}")

fv_continuous = continuous_compound(P, r, t)
print(f"连续复利终值: ¥{fv_continuous:,.2f}  收益: ¥{fv_continuous - P:,.2f}")
```

**例题 1-2：贷款分期计算器（等额本息）**

```python
"""
问题：编写一个贷款计算器，计算等额本息还款的月供和总利息。
公式：月供 = P × r × (1+r)^n / ((1+r)^n - 1)
P=贷款总额, r=月利率, n=还款月数

要求：
1. 计算月供金额
2. 输出完整的还款计划表（前12期）
3. 抛出异常处理：贷款金额不能为负，年限必须是正整数
"""
class LoanCalculator:
    def __init__(self, principal: float, annual_rate: float, years: int):
        if principal <= 0:
            raise ValueError("贷款金额必须大于0")
        if years <= 0 or not isinstance(years, int):
            raise ValueError("贷款年限必须为正整数")

        self.principal = principal
        self.monthly_rate = annual_rate / 100 / 12
        self.months = years * 12

    def monthly_payment(self) -> float:
        """计算每月还款额（等额本息）"""
        r = self.monthly_rate
        n = self.months
        if r == 0:
            return self.principal / n
        payment = self.principal * r * (1 + r) ** n / ((1 + r) ** n - 1)
        return round(payment, 2)

    def amortization_schedule(self) -> list[dict]:
        """生成还款计划表"""
        payment = self.monthly_payment()
        balance = self.principal
        schedule = []

        for month in range(1, self.months + 1):
            interest = round(balance * self.monthly_rate, 2)
            principal_paid = round(payment - interest, 2)
            balance = round(balance - principal_paid, 2)
            schedule.append({
                "期数": month,
                "月供": payment,
                "利息": interest,
                "本金": principal_paid,
                "剩余本金": max(balance, 0),
            })

        return schedule

    def summary(self) -> dict:
        schedule = self.amortization_schedule()
        total_payment = sum(row["月供"] for row in schedule)
        return {
            "贷款金额": self.principal,
            "月供": self.monthly_payment(),
            "还款总额": round(total_payment, 2),
            "总利息": round(total_payment - self.principal, 2),
        }

# 使用示例
try:
    loan = LoanCalculator(principal=500000, annual_rate=3.85, years=20)
    info = loan.summary()
    print(f"贷款金额: ¥{info['贷款金额']:,.0f}")
    print(f"每月还款: ¥{info['月供']:,.2f}")
    print(f"还款总额: ¥{info['还款总额']:,.2f}")
    print(f"总利息:   ¥{info['总利息']:,.2f}")

    print("\n--- 前12期还款计划 ---")
    print(f"{'期数':<6}{'月供':<12}{'利息':<12}{'本金':<12}{'剩余本金':<12}")
    for row in loan.amortization_schedule()[:12]:
        print(f"{row['期数']:<6}{row['月供']:<12.2f}{row['利息']:<12.2f}{row['本金']:<12.2f}{row['剩余本金']:<12.2f}")
except ValueError as e:
    print(f"输入错误: {e}")
```

**例题 1-3：汇率换算工具**

```python
"""
问题：用面向对象方式设计一个多币种汇率换算器。
支持 USD/CNY/EUR/JPY/GBP 之间的互相转换。
使用字典存储汇率表，用类方法实现转换。
"""
class CurrencyConverter:
    # 以 USD 为基准的汇率表（实际项目应从 API 获取）
    _rates: dict[str, float] = {
        "USD": 1.0000,
        "CNY": 7.2456,
        "EUR": 0.9225,
        "JPY": 154.82,
        "GBP": 0.7912,
    }

    def __init__(self):
        self.history: list[dict] = []  # 转换历史

    def convert(self, amount: float, from_currency: str, to_currency: str) -> float:
        """将金额从一种货币转换为另一种"""
        from_currency = from_currency.upper()
        to_currency = to_currency.upper()

        for code in [from_currency, to_currency]:
            if code not in self._rates:
                raise ValueError(f"不支持的货币类型: {code}")

        # 先转为 USD，再从 USD 转目标货币
        usd_amount = amount / self._rates[from_currency]
        result = round(usd_amount * self._rates[to_currency], 2)

        # 记录历史
        self.history.append({
            "金额": amount,
            "从": from_currency,
            "到": to_currency,
            "结果": result,
        })
        return result

    def show_history(self):
        """显示转换历史"""
        for i, record in enumerate(self.history, 1):
            print(f"{i}. {record['金额']} {record['从']} → {record['结果']} {record['到']}")

    @classmethod
    def update_rate(cls, currency: str, rate: float):
        """更新汇率（类方法）"""
        cls._rates[currency.upper()] = rate
        print(f"已更新 {currency.upper()} 汇率: {rate}")

# 使用
cc = CurrencyConverter()
print(f"100 USD = {cc.convert(100, 'USD', 'CNY')} CNY")
print(f"1000 CNY = {cc.convert(1000, 'CNY', 'EUR')} EUR")
print(f"500 EUR = {cc.convert(500, 'EUR', 'JPY')} JPY")

print("\n--- 转换历史 ---")
cc.show_history()
```

---

## <a id="2"></a>第二阶段：Python 进阶

### 2.1 迭代器与生成器

```python
# ---- 迭代器协议 ----
class CountDown:
    """自定义迭代器：倒计时"""
    def __init__(self, start: int):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        self.current -= 1
        return self.current + 1

for num in CountDown(5):
    print(num)  # 5, 4, 3, 2, 1

# ---- 生成器函数（处理大数据必备） ----
def fibonacci(n: int):
    """生成前 n 个斐波那契数"""
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

print(list(fibonacci(10)))  # [0,1,1,2,3,5,8,13,21,34]

# ---- 生成器表达式 ----
squares = (x**2 for x in range(10**7))  # 不占内存
print(next(squares))  # 0
print(next(squares))  # 1
```

### 2.2 装饰器深入

```python
import time
import functools
from typing import Callable, Any

# ---- 带参数的装饰器 ----
def retry(max_attempts: int = 3, delay: float = 1.0):
    """失败自动重试的装饰器"""
    def decorator(func: Callable):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"第{attempt}次失败: {e}，{delay}秒后重试...")
                    time.sleep(delay)
            return None
        return wrapper
    return decorator

@retry(max_attempts=3, delay=0.5)
def unstable_api_call(url: str):
    import random
    if random.random() < 0.7:
        raise ConnectionError("网络错误")
    return f"成功获取 {url}"

# ---- 类装饰器 ----
class Singleton:
    """单例模式装饰器"""
    def __init__(self, cls):
        self._cls = cls
        self._instance = None

    def __call__(self, *args, **kwargs):
        if self._instance is None:
            self._instance = self._cls(*args, **kwargs)
        return self._instance

@Singleton
class DatabaseConfig:
    def __init__(self):
        self.host = "localhost"
        print("初始化数据库配置（仅执行一次）")

# 多次创建，始终返回同一实例
db1 = DatabaseConfig()
db2 = DatabaseConfig()
print(db1 is db2)  # True
```

### 2.3 上下文管理器

```python
from contextlib import contextmanager
import sqlite3
import time

# ---- 基于类的上下文管理器 ----
class Timer:
    """计时上下文管理器"""
    def __enter__(self):
        self.start = time.time()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.elapsed = time.time() - self.start
        print(f"耗时: {self.elapsed:.4f}s")
        return False  # 不吞异常

with Timer():
    time.sleep(0.5)

# ---- 基于生成器的上下文管理器 ----
@contextmanager
def database_connection(db_path: str):
    """自动管理数据库连接的上下文管理器"""
    conn = sqlite3.connect(db_path)
    try:
        yield conn          # 将连接交给 with 块
        conn.commit()       # 正常退出时提交
    except Exception:
        conn.rollback()     # 异常时回滚
        raise
    finally:
        conn.close()        # 必然关闭连接

# 使用
# with database_connection("app.db") as conn:
#     conn.execute("INSERT INTO users VALUES (?, ?)", ("张三", 25))
```

### 2.4 多线程与多进程

```python
import threading
import concurrent.futures
import time

# ---- 线程池（I/O 密集型任务）----
def download_url(url: str) -> str:
    """模拟下载"""
    time.sleep(1)
    return f"下载完成: {url}"

urls = [f"https://api.example.com/data/{i}" for i in range(10)]

with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    futures = {executor.submit(download_url, url): url for url in urls}
    for future in concurrent.futures.as_completed(futures):
        print(future.result())

# ---- 进程池（CPU 密集型任务）----
def cpu_intensive(n: int) -> int:
    """计算密集型操作"""
    return sum(i * i for i in range(n))

with concurrent.futures.ProcessPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(cpu_intensive, [10**6] * 8))
```

### 2.5 异步编程（asyncio）

```python
import asyncio
import aiohttp

# ---- 异步函数基础 ----
async def fetch_data(delay: int, name: str) -> str:
    """模拟异步数据获取"""
    await asyncio.sleep(delay)  # 模拟 I/O 等待
    return f"{name} 完成"

async def main():
    # 并发执行（总耗时 = max(delay)，不是 sum(delay)）
    tasks = [
        fetch_data(2, "任务A"),
        fetch_data(1, "任务B"),
        fetch_data(3, "任务C"),
    ]
    results = await asyncio.gather(*tasks)
    print(results)  # ['任务A 完成', '任务B 完成', '任务C 完成']

    # 谁先完成先拿谁的结果
    for coro in asyncio.as_completed(tasks):
        result = await coro
        print(f"率先完成: {result}")

# asyncio.run(main())

# ---- aiohttp 异步 HTTP 请求 ----
async def async_fetch_urls(urls: list[str]) -> list[dict]:
    async with aiohttp.ClientSession() as session:
        async def fetch(url: str):
            async with session.get(url) as resp:
                return await resp.json()

        return await asyncio.gather(*[fetch(url) for url in urls])
```

### 2.6 常用标准库速查

| 模块 | 用途 | 常用场景 |
|------|------|----------|
| `collections` | `Counter`, `defaultdict`, `OrderedDict`, `deque` | 计数、分组、队列 |
| `itertools` | `chain`, `groupby`, `combinations`, `product` | 组合迭代、排列组合 |
| `functools` | `lru_cache`, `partial`, `reduce`, `wraps` | 缓存、偏函数、装饰器 |
| `dataclasses` | `@dataclass` | 数据载体，替代简单类 |
| `pathlib` | `Path` | 跨平台文件路径操作 |
| `typing` | `List`, `Dict`, `Optional`, `Union`, `Literal` | 类型注解 |
| `logging` | `getLogger`, `StreamHandler` | 项目日志 |
| `argparse` | `ArgumentParser` | CLI 工具 |
| `re` | `search`, `sub`, `findall`, `compile` | 正则匹配 |
| `enum` | `Enum`, `IntEnum` | 枚举类型 |
| `dataclasses` | `@dataclass`, `field()` | 数据类 |

### 🎯 第二阶段检验标准

- [ ] 理解生成器的惰性求值原理，能写自定义生成器
- [ ] 掌握装饰器的本质（闭包），能写带参数装饰器
- [ ] 会区分 I/O 密集（用线程）和 CPU 密集（用进程）
- [ ] 理解 `async/await` 并能在实践中使用
- [ ] 熟悉 10+ 个标准库模块

---

### 📝 经济方向例题 — 第二阶段

**例题 2-1：股票价格数据流生成器**

```python
"""
问题：模拟生成一支股票的每日收盘价数据。
一只股票初始价格 100 元，每天价格随机波动 ±2%（正态分布）。
用生成器实现，要求支持分批读取（每批30个交易日），
避免一次性加载全部数据到内存。
"""
import random
import numpy as np
from collections import deque

def stock_price_generator(initial_price: float, volatility: float = 0.02, days: int = 252):
    """
    股票价格生成器（几何布朗运动简化版）
    initial_price: 初始价格
    volatility: 日波动率
    days: 总交易日数（一年约252个交易日）
    """
    price = initial_price
    for day in range(1, days + 1):
        # 对数收益率：r ~ N(0.0002, volatility²)
        daily_return = np.random.normal(0.0002, volatility)
        price *= (1 + daily_return)
        yield {"day": day, "price": round(price, 2), "return": round(daily_return * 100, 4)}

def batch_reader(generator, batch_size: int = 30):
    """分批读取生成器数据"""
    batch = []
    for item in generator:
        batch.append(item)
        if len(batch) >= batch_size:
            yield batch
            batch = []
    if batch:
        yield batch

# 模拟一年的数据
print("--- 模拟股票年度走势 ---")
gen = stock_price_generator(100, volatility=0.025)
for batch in batch_reader(gen, 30):
    month_prices = [d["price"] for d in batch]
    start_price = month_prices[0]
    end_price = month_prices[-1]
    max_price = max(month_prices)
    min_price = min(month_prices)
    print(f"月区间: {start_price:.2f}→{end_price:.2f} | 最高:{max_price:.2f} | 最低:{min_price:.2f} | 波动:{(end_price/start_price-1)*100:+.2f}%")
```

**例题 2-2：带缓存的财务报表数据获取**

```python
"""
问题：设计一个装饰器 @cache_finance_data，
缓存从数据库/API获取的财务数据。相同参数的查询在5分钟内直接返回缓存。
使用 functools.lru_cache 的思路，但要支持自定义过期时间。
"""
import time
import hashlib
import json
from functools import wraps
from typing import Any

# 简易内存缓存
_cache_store: dict[str, tuple[float, Any]] = {}

def cache_finance_data(ttl_seconds: int = 300):
    """带过期时间的缓存装饰器，用于财务数据"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            # 用参数生成缓存键
            key_str = f"{func.__name__}:{args}:{sorted(kwargs.items())}"
            cache_key = hashlib.md5(key_str.encode()).hexdigest()

            # 检查缓存
            if cache_key in _cache_store:
                timestamp, value = _cache_store[cache_key]
                if time.time() - timestamp < ttl_seconds:
                    return value
                else:
                    del _cache_store[cache_key]

            # 执行函数
            result = func(*args, **kwargs)
            _cache_store[cache_key] = (time.time(), result)
            return result
        return wrapper
    return decorator

@cache_finance_data(ttl_seconds=120)
def get_stock_financials(ticker: str, year: int, quarter: int) -> dict:
    """模拟从API获取股票财务数据（耗时操作）"""
    time.sleep(0.8)  # 模拟网络延迟
    return {
        "ticker": ticker,
        "year": year,
        "quarter": f"Q{quarter}",
        "revenue": round(np.random.uniform(1e9, 5e9), 0),
        "net_profit": round(np.random.uniform(1e8, 1e9), 0),
        "eps": round(np.random.uniform(1, 10), 2),
        "pe_ratio": round(np.random.uniform(10, 30), 2),
    }

# 测试缓存效果
print("首次请求（无缓存）:")
t0 = time.time()
data1 = get_stock_financials("AAPL", 2025, 4)
print(f"耗时: {time.time() - t0:.3f}s, 数据: {data1}")

print("\n第二次请求（命中缓存）:")
t0 = time.time()
data2 = get_stock_financials("AAPL", 2025, 4)
print(f"耗时: {time.time() - t0:.3f}s, 数据: {data2}")

print(f"\n缓存命中: {data1 is data2}")  # True
```

**例题 2-3：投资组合异步数据聚合**

```python
"""
问题：一个投资组合包含多只股票，需要异步获取每只股票的实时价格和财务数据。
用 asyncio 实现并发请求，计算组合总市值和收益率。
"""
import asyncio

async def fetch_stock_price(ticker: str) -> dict:
    """异步获取股票实时价格（模拟API调用）"""
    delay = np.random.uniform(0.2, 0.8)
    await asyncio.sleep(delay)
    return {"ticker": ticker, "price": round(np.random.uniform(50, 500), 2), "delay": round(delay, 3)}

async def fetch_stock_financials(ticker: str) -> dict:
    """异步获取财务指标"""
    await asyncio.sleep(np.random.uniform(0.3, 1.0))
    return {
        "ticker": ticker,
        "market_cap": round(np.random.uniform(1e10, 3e12), 0),
        "pe": round(np.random.uniform(10, 40), 2),
        "dividend_yield": round(np.random.uniform(0, 5), 2),
    }

class PortfolioAnalyzer:
    def __init__(self, holdings: dict[str, int]):
        """
        holdings: {"AAPL": 100, "GOOGL": 50, ...}  股票代码 → 持股数量
        """
        self.holdings = holdings

    async def analyze(self) -> dict:
        """并发获取所有数据并分析"""
        tickers = list(self.holdings.keys())

        # 并发获取价格和财务数据
        prices_task = asyncio.gather(*[fetch_stock_price(t) for t in tickers])
        financials_task = asyncio.gather(*[fetch_stock_financials(t) for t in tickers])

        prices, financials = await asyncio.gather(prices_task, financials_task)

        # 构建分析结果
        price_map = {p["ticker"]: p["price"] for p in prices}
        fin_map = {f["ticker"]: f for f in financials}

        total_value = 0
        breakdown = []
        for ticker, shares in self.holdings.items():
            mv = shares * price_map[ticker]
            total_value += mv
            pe = fin_map[ticker]["pe"]
            div_yield = fin_map[ticker]["dividend_yield"]
            # 简单的估值评分（PE越低越好，分红越高越好）
            score = round((30 / pe) * 50 + (div_yield / 5) * 50, 1)
            breakdown.append({
                "股票": ticker,
                "持仓": shares,
                "现价": price_map[ticker],
                "市值": round(mv, 2),
                "占比": 0,  # 等计算完再填
                "PE": pe,
                "股息率": f"{div_yield}%",
                "综合评分": score,
            })

        for item in breakdown:
            item["占比"] = f"{item['市值'] / total_value * 100:.1f}%"

        return {
            "总市值": round(total_value, 2),
            "持仓明细": sorted(breakdown, key=lambda x: x["市值"], reverse=True),
        }

# 运行
async def main():
    portfolio = PortfolioAnalyzer({"AAPL": 200, "GOOGL": 80, "MSFT": 150, "TSLA": 60})
    result = await portfolio.analyze()
    print(f"组合总市值: ¥{result['总市值']:,.2f}")
    print(f"\n{'股票':<8}{'持仓':<8}{'现价':<10}{'市值':<14}{'占比':<8}{'PE':<8}{'股息率':<10}{'评分':<8}")
    for item in result["持仓明细"]:
        print(f"{item['股票']:<8}{item['持仓']:<8}{item['现价']:<10}{item['市值']:<14,.2f}{item['占比']:<8}{item['PE']:<8}{item['股息率']:<10}{item['综合评分']:<8}")

# asyncio.run(main())
```

---

## <a id="3"></a>第三阶段：数据库与存储

### 3.1 SQL 基础（以 PostgreSQL 为例）

```sql
-- 创建表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 增删改查
INSERT INTO users (username, email) VALUES ('zhangsan', 'zs@example.com');
UPDATE users SET email = 'new_email@example.com' WHERE id = 1;
DELETE FROM users WHERE id = 1;
SELECT * FROM users WHERE created_at >= '2026-01-01' ORDER BY created_at DESC LIMIT 10;

-- 关联查询
SELECT u.username, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id
HAVING COUNT(o.id) > 5;
```

### 3.2 Python 操作数据库

```python
# ---- SQLAlchemy ORM（企业级首选）----
from sqlalchemy import create_engine, Column, String, Integer, DateTime
from sqlalchemy.orm import DeclarativeBase, Session, Mapped, mapped_column
from datetime import datetime
from typing import Optional

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False)
    email: Mapped[str] = mapped_column(String(100), unique=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.now)

# 创建引擎和表
engine = create_engine("postgresql://user:password@localhost:5432/mydb")
Base.metadata.create_all(engine)

# CRUD 操作
with Session(engine) as session:
    # 增
    user = User(username="zhangsan", email="zs@example.com")
    session.add(user)
    session.commit()

    # 查
    users = session.query(User).filter(User.username.like("%san%")).all()

    # 改
    user.email = "new_email@example.com"
    session.commit()

    # 删
    session.delete(user)
    session.commit()
```

### 3.3 Redis 缓存

```python
import redis
import json
from functools import wraps

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# 基础操作
r.set("key", "value", ex=3600)  # 1小时过期
value = r.get("key")
r.hset("user:1", mapping={"name": "张三", "age": "25"})

# 缓存装饰器
def cache_result(ttl: int = 300):
    """Redis 缓存装饰器"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            cache_key = f"{func.__name__}:{args}:{kwargs}"
            cached = r.get(cache_key)
            if cached:
                return json.loads(cached)
            result = func(*args, **kwargs)
            r.set(cache_key, json.dumps(result), ex=ttl)
            return result
        return wrapper
    return decorator

@cache_result(ttl=600)
def expensive_db_query(user_id: int):
    """昂贵的数据库查询，结果缓存10分钟"""
    # ... 数据库查询 ...
    return {"user_id": user_id, "data": "..."}
```

### 🎯 第三阶段检验标准

- [ ] 能独立设计数据库表结构（范式、索引、外键）
- [ ] 掌握 SQLAlchemy ORM 的 session 管理
- [ ] 会使用 Redis 实现缓存策略

---

### 📝 经济方向例题 — 第三阶段

**例题 3-1：证券交易数据库设计**

```python
"""
问题：设计一个简化的证券交易系统数据库，包含：
- 用户表（users）
- 账户表（accounts）：一个用户可有多个账户
- 持仓表（positions）
- 交易记录表（transactions）
- 股票信息表（stocks）

要求：
1. 写出完整的 SQL DDL（PostgreSQL）
2. 用 SQLAlchemy ORM 实现
3. 编写一个查询：计算每个用户的持仓总市值
"""
from sqlalchemy import (create_engine, Column, String, Integer, Float,
                        DateTime, ForeignKey, Enum, func, Numeric)
from sqlalchemy.orm import (DeclarativeBase, Mapped, mapped_column,
                            relationship, Session)
from datetime import datetime
from decimal import Decimal
import enum

class Base(DeclarativeBase):
    pass

class TradeType(enum.Enum):
    BUY = "买入"
    SELL = "卖出"

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True)
    email: Mapped[str] = mapped_column(String(100))
    created_at: Mapped[datetime] = mapped_column(default=datetime.now)
    # 关联
    accounts = relationship("Account", back_populates="user")

class Account(Base):
    __tablename__ = "accounts"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    account_type: Mapped[str] = mapped_column(String(20))  # "现金账户"/"保证金账户"
    balance: Mapped[float] = mapped_column(default=0.0)     # 可用余额
    frozen: Mapped[float] = mapped_column(default=0.0)      # 冻结金额
    user = relationship("User", back_populates="accounts")
    positions = relationship("Position", back_populates="account")
    transactions = relationship("Transaction", back_populates="account")

class Stock(Base):
    __tablename__ = "stocks"

    id: Mapped[int] = mapped_column(primary_key=True)
    ticker: Mapped[str] = mapped_column(String(10), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(100))
    current_price: Mapped[float] = mapped_column(default=0.0)
    market_cap: Mapped[float] = mapped_column(default=0.0)

class Position(Base):
    __tablename__ = "positions"

    id: Mapped[int] = mapped_column(primary_key=True)
    account_id: Mapped[int] = mapped_column(ForeignKey("accounts.id"))
    stock_id: Mapped[int] = mapped_column(ForeignKey("stocks.id"))
    quantity: Mapped[int] = mapped_column(default=0)        # 持仓数量
    avg_cost: Mapped[float] = mapped_column(default=0.0)    # 平均成本
    account = relationship("Account", back_populates="positions")
    stock = relationship("Stock")

class Transaction(Base):
    __tablename__ = "transactions"

    id: Mapped[int] = mapped_column(primary_key=True)
    account_id: Mapped[int] = mapped_column(ForeignKey("accounts.id"))
    stock_id: Mapped[int] = mapped_column(ForeignKey("stocks.id"))
    trade_type: Mapped[TradeType]  # 买入/卖出
    quantity: Mapped[int]
    price: Mapped[float]
    amount: Mapped[float]         # 成交金额 = price × quantity
    commission: Mapped[float] = mapped_column(default=0.0)  # 手续费
    traded_at: Mapped[datetime] = mapped_column(default=datetime.now)
    account = relationship("Account", back_populates="transactions")
    stock = relationship("Stock")

# ---- 查询：计算每个用户持仓总市值 ----
def get_user_portfolio_value(session: Session) -> list[dict]:
    """查询每个用户的持仓总市值和盈亏"""
    results = (
        session.query(
            User.username,
            func.sum(Position.quantity * Stock.current_price).label("total_market_value"),
            func.sum(Position.quantity * Position.avg_cost).label("total_cost"),
            func.count(Position.id).label("position_count"),
        )
        .join(Account, User.id == Account.user_id)
        .join(Position, Account.id == Position.account_id)
        .join(Stock, Position.stock_id == Stock.id)
        .filter(Position.quantity > 0)
        .group_by(User.id, User.username)
        .all()
    )
    return [
        {
            "用户名": r.username,
            "总市值": float(r.total_market_value or 0),
            "总成本": float(r.total_cost or 0),
            "盈亏": float((r.total_market_value or 0) - (r.total_cost or 0)),
            "盈亏率": f"{((r.total_market_value or 0) / (r.total_cost or 0) - 1) * 100:.2f}%"
            if r.total_cost else "N/A",
            "持仓数": r.position_count,
        }
        for r in results
    ]
```

**例题 3-2：股票实时行情 Redis 缓存**

```python
"""
问题：用 Redis 实现股票实时行情缓存。
要求：
1. 使用 Hash 存储每只股票的行情数据（价格、涨跌幅、成交量等）
2. 使用 Sorted Set 按涨跌幅排名
3. 设置 5 秒过期模拟实时推送
"""
import redis
import json
import random
from typing import Optional

r = redis.Redis(host='localhost', port=6379, decode_responses=True,
                socket_connect_timeout=2)

class StockQuoteCache:
    CACHE_TTL = 5  # 行情缓存5秒（模拟实时）
    RANKING_KEY = "stock:ranking:change_pct"

    @staticmethod
    def update_quote(ticker: str, price: float, change_pct: float, volume: int):
        """更新单只股票行情（用 Redis Hash）"""
        key = f"stock:quote:{ticker}"
        pipe = r.pipeline()
        pipe.hset(key, mapping={
            "price": str(price),
            "change_pct": str(round(change_pct, 2)),
            "volume": str(volume),
            "updated_at": str(int(1000 * __import__('time').time())),
        })
        pipe.expire(key, StockQuoteCache.CACHE_TTL)
        # 更新排行榜（Sorted Set）
        pipe.zadd(StockQuoteCache.RANKING_KEY, {ticker: change_pct})
        pipe.expire(StockQuoteCache.RANKING_KEY, StockQuoteCache.CACHE_TTL)
        pipe.execute()

    @staticmethod
    def get_quote(ticker: str) -> Optional[dict]:
        key = f"stock:quote:{ticker}"
        data = r.hgetall(key)
        if not data:
            return None
        return {
            "代码": ticker,
            "现价": float(data["price"]),
            "涨跌幅": f"{float(data['change_pct']):+.2f}%",
            "成交量": f"{int(data['volume']):,}",
            "更新时间": data["updated_at"],
        }

    @staticmethod
    def get_top_gainers(n: int = 5) -> list:
        """涨幅榜 Top N"""
        return r.zrevrange(StockQuoteCache.RANKING_KEY, 0, n - 1, withscores=True)

    @staticmethod
    def get_top_losers(n: int = 5) -> list:
        """跌幅榜 Top N"""
        return r.zrange(StockQuoteCache.RANKING_KEY, 0, n - 1, withscores=True)

# 模拟推送行情数据
stocks = ["AAPL", "GOOGL", "MSFT", "TSLA", "NVDA", "AMD", "BABA", "JD", "PDD"]
for ticker in stocks:
    price = random.uniform(50, 500)
    change = random.uniform(-8, 8)
    volume = random.randint(100000, 50000000)
    StockQuoteCache.update_quote(ticker, round(price, 2), round(change, 2), volume)

# 查询
print("--- 涨幅榜 Top 5 ---")
for ticker, score in StockQuoteCache.get_top_gainers(5):
    quote = StockQuoteCache.get_quote(ticker)
    if quote:
        print(f"  {ticker}: {quote['涨跌幅']} (¥{quote['现价']})")

print("\n--- 跌幅榜 Top 5 ---")
for ticker, score in StockQuoteCache.get_top_losers(5):
    quote = StockQuoteCache.get_quote(ticker)
    if quote:
        print(f"  {ticker}: {quote['涨跌幅']} (¥{quote['现价']})")
```

---

## <a id="4"></a>第四阶段：Web 前端基础

> AI 全栈开发者需要具备基本的前端能力，能以最少代码完成界面开发。

### 4.1 HTML5 速览

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI 全栈应用</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>AI 图像分析平台</h1>
        <nav>
            <a href="/">首页</a>
            <a href="/upload">上传图片</a>
            <a href="/history">历史记录</a>
        </nav>
    </header>

    <main>
        <section id="upload-section">
            <input type="file" id="image-input" accept="image/*">
            <button id="analyze-btn">AI 分析</button>
            <div id="result-container"></div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 AI Full-Stack App</p>
    </footer>

    <script src="app.js"></script>
</body>
</html>
```

### 4.2 CSS3 关键布局

```css
/* ---- Flexbox 布局 ---- */
.container {
    display: flex;
    justify-content: space-between;  /* 主轴对齐 */
    align-items: center;             /* 交叉轴对齐 */
    gap: 16px;                       /* 间距 */
    flex-wrap: wrap;                 /* 换行 */
}

/* ---- Grid 布局 ---- */
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 24px;
}

/* ---- 响应式设计 ---- */
@media (max-width: 768px) {
    .grid-container {
        grid-template-columns: 1fr;
    }
    nav {
        flex-direction: column;
    }
}

/* ---- AI 应用常用样式 ---- */
.card {
    background: #ffffff;
    border-radius: 12px;
    padding: 24px;
    box-shadow: 0 2px 12px rgba(0,0,0,0.08);
    transition: transform 0.2s, box-shadow 0.2s;
}
.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 4px 20px rgba(0,0,0,0.12);
}
```

### 4.3 JavaScript 核心（ES6+）

```javascript
// ---- 变量声明 ----
const API_URL = 'http://localhost:8000/api';
let currentUser = null;

// ---- 箭头函数 ----
const double = x => x * 2;
const greet = (name) => `你好，${name}！`;

// ---- 解构与展开 ----
const { name, age } = user;
const merged = { ...obj1, ...obj2 };
const [first, ...rest] = array;

// ---- 异步：async/await ----
async function analyzeImage(file) {
    const formData = new FormData();
    formData.append('image', file);

    try {
        const response = await fetch(`${API_URL}/analyze`, {
            method: 'POST',
            body: formData,
        });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const data = await response.json();
        renderResult(data);
    } catch (error) {
        console.error('分析失败:', error);
        showError('图片分析失败，请重试');
    }
}

// ---- DOM 操作 ----
document.getElementById('analyze-btn')
    .addEventListener('click', () => {
        const file = document.getElementById('image-input').files[0];
        if (!file) {
            alert('请先选择图片');
            return;
        }
        analyzeImage(file);
    });

function renderResult(data) {
    const container = document.getElementById('result-container');
    container.innerHTML = `
        <div class="card">
            <h3>分析结果</h3>
            <pre>${JSON.stringify(data, null, 2)}</pre>
        </div>
    `;
}
```

### 4.4 现代前端框架选型

| 框架 | 适用场景 | 推荐度 |
|------|----------|--------|
| **React + Next.js** | 复杂交互、SPA、SSR | ⭐⭐⭐⭐⭐（AI应用首选） |
| **Vue 3 + Nuxt** | 中小型项目、快速开发 | ⭐⭐⭐⭐ |
| **SvelteKit** | 轻量级项目 | ⭐⭐⭐ |
| **HTMX + Alpine.js** | 后端主导的全栈、低复杂度 | ⭐⭐⭐⭐ |

### 4.5 React 快速上手（AI 全栈最常用）

```jsx
// App.jsx — 一个完整的 AI 对话界面
import { useState, useRef, useEffect } from 'react';
import './App.css';

function App() {
    const [messages, setMessages] = useState([]);
    const [input, setInput] = useState('');
    const [loading, setLoading] = useState(false);
    const chatEndRef = useRef(null);

    const scrollToBottom = () => {
        chatEndRef.current?.scrollIntoView({ behavior: 'smooth' });
    };

    useEffect(() => { scrollToBottom(); }, [messages]);

    const sendMessage = async () => {
        if (!input.trim() || loading) return;

        const userMsg = { role: 'user', content: input };
        setMessages(prev => [...prev, userMsg]);
        setInput('');
        setLoading(true);

        try {
            const res = await fetch('http://localhost:8000/chat', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ messages: [...messages, userMsg] }),
            });
            const data = await res.json();
            setMessages(prev => [...prev, { role: 'assistant', content: data.reply }]);
        } catch (err) {
            setMessages(prev => [...prev, { role: 'assistant', content: '⚠️ 请求失败' }]);
        } finally {
            setLoading(false);
        }
    };

    return (
        <div className="app">
            <header className="app-header">
                <h1>🤖 AI Chat</h1>
            </header>

            <main className="chat-container">
                {messages.map((msg, i) => (
                    <div key={i} className={`message ${msg.role}`}>
                        <div className="avatar">{msg.role === 'user' ? '👤' : '🤖'}</div>
                        <div className="content">{msg.content}</div>
                    </div>
                ))}
                {loading && <div className="typing-indicator">AI正在思考...</div>}
                <div ref={chatEndRef} />
            </main>

            <footer className="input-area">
                <input
                    value={input}
                    onChange={e => setInput(e.target.value)}
                    onKeyDown={e => e.key === 'Enter' && sendMessage()}
                    placeholder="输入消息..."
                    disabled={loading}
                />
                <button onClick={sendMessage} disabled={loading}>发送</button>
            </footer>
        </div>
    );
}

export default App;
```

### 🎯 第四阶段检验标准

- [ ] 能编写语义化的 HTML 结构
- [ ] 掌握 Flexbox + Grid 完成响应式布局
- [ ] 会用 `async/await` 与后端 API 交互
- [ ] 能用 React 写一个带状态管理的单页应用

---

### 📝 经济方向例题 — 第四阶段

**例题 4-1：股票实时行情看板（React）**

```jsx
/*
问题：用 React 构建一个股票行情看板组件。
要求：
1. 从 API 获取实时股票数据
2. 用颜色标注涨跌（红涨绿跌）
3. 支持按涨跌幅排序
4. 每10秒自动刷新（模拟实时推送）
*/
import { useState, useEffect, useCallback } from 'react';

const API_URL = 'http://localhost:8000/api/stocks';

function StockDashboard() {
    const [stocks, setStocks] = useState([]);
    const [sortBy, setSortBy] = useState('change_pct');
    const [sortDir, setSortDir] = useState('desc');
    const [loading, setLoading] = useState(true);

    const fetchQuotes = useCallback(async () => {
        try {
            const res = await fetch(`${API_URL}/quotes`);
            const data = await res.json();
            setStocks(data);
            setLoading(false);
        } catch (err) {
            console.error('行情获取失败:', err);
        }
    }, []);

    // 首次加载 + 每10秒刷新
    useEffect(() => {
        fetchQuotes();
        const timer = setInterval(fetchQuotes, 10000);
        return () => clearInterval(timer);
    }, [fetchQuotes]);

    const sorted = [...stocks].sort((a, b) => {
        const val = sortDir === 'desc' ? b[sortBy] - a[sortBy] : a[sortBy] - b[sortBy];
        return val;
    });

    const toggleSort = (field) => {
        if (sortBy === field) {
            setSortDir(d => d === 'desc' ? 'asc' : 'desc');
        } else {
            setSortBy(field);
            setSortDir('desc');
        }
    };

    if (loading) return <div className="loading">加载行情数据中...</div>;

    return (
        <div className="dashboard">
            <h2>实时行情看板</h2>
            <table className="stock-table">
                <thead>
                    <tr>
                        <th>代码</th>
                        <th>名称</th>
                        <th onClick={() => toggleSort('price')}>
                            现价 {sortBy==='price' && (sortDir==='desc'?'↓':'↑')}
                        </th>
                        <th onClick={() => toggleSort('change_pct')}>
                            涨跌幅 {sortBy==='change_pct' && (sortDir==='desc'?'↓':'↑')}
                        </th>
                        <th onClick={() => toggleSort('volume')}>
                            成交量 {sortBy==='volume' && (sortDir==='desc'?'↓':'↑')}
                        </th>
                    </tr>
                </thead>
                <tbody>
                    {sorted.map(stock => (
                        <tr key={stock.ticker}>
                            <td className="ticker">{stock.ticker}</td>
                            <td>{stock.name}</td>
                            <td>¥{stock.price.toFixed(2)}</td>
                            <td className={stock.change_pct >= 0 ? 'up' : 'down'}>
                                {stock.change_pct >= 0 ? '+' : ''}{stock.change_pct.toFixed(2)}%
                            </td>
                            <td>{stock.volume.toLocaleString()}</td>
                        </tr>
                    ))}
                </tbody>
            </table>
            <div className="refresh-hint">每10秒自动刷新</div>
        </div>
    );
}
```

```css
/* 配套 CSS */
.stock-table { width: 100%; border-collapse: collapse; }
.stock-table th, .stock-table td { padding: 12px 16px; text-align: right; }
.stock-table th { background: #f5f5f5; cursor: pointer; }
.stock-table .ticker { font-weight: bold; text-align: left; }
.up { color: #e63946; }    /* 红色 = 涨 */
.down { color: #2a9d8f; }  /* 绿色 = 跌 */
```

---

## <a id="5"></a>第五阶段：Web 后端开发

### 5.1 FastAPI（AI 全栈首选框架）

```python
"""
FastAPI 是 AI 全栈开发的最佳选择：
- 原生异步支持 → 处理高并发 AI 推理请求
- 自动生成 OpenAPI / Swagger 文档
- Pydantic 数据校验 → 类型安全
- 与 Starlette 生态兼容（WebSocket、中间件）
"""
from fastapi import FastAPI, HTTPException, UploadFile, File, Depends
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel, Field
from typing import Optional
import uvicorn

app = FastAPI(title="AI 全栈服务", version="1.0.0")

# ---- CORS 配置（允许前端跨域访问）----
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# ========== 路由 ==========

@app.get("/")
async def root():
    return {"message": "AI 全栈 API 服务运行中"}

# ---- 路径参数 ----
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return {"user_id": user_id, "name": f"用户{user_id}"}

# ---- 查询参数 ----
@app.get("/search")
async def search(q: str, page: int = 1, limit: int = 20):
    return {"query": q, "page": page, "limit": limit}

# ---- POST 请求 ----
class ChatRequest(BaseModel):
    messages: list[dict] = Field(..., description="对话历史")
    temperature: float = Field(0.7, ge=0.0, le=2.0)
    max_tokens: int = Field(1024, ge=1, le=4096)

class ChatResponse(BaseModel):
    reply: str
    tokens_used: int
    model: str

@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    # 调用 AI 模型（示例）
    last_message = request.messages[-1]["content"] if request.messages else ""
    return ChatResponse(
        reply=f"收到你的消息: {last_message}",
        tokens_used=len(last_message),
        model="gpt-4o",
    )

# ---- 文件上传 ----
@app.post("/upload/image")
async def upload_image(file: UploadFile = File(...)):
    contents = await file.read()
    file_size_mb = len(contents) / (1024 * 1024)
    return {"filename": file.filename, "size_mb": round(file_size_mb, 2)}

# ---- 依赖注入 ----
def get_api_key(api_key: str = Depends(lambda: "default-key")):
    return api_key

@app.get("/protected")
async def protected_route(api_key: str = Depends(get_api_key)):
    return {"api_key": api_key}

# 启动：uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### 5.2 项目分层架构

```
backend/
├── main.py                 # FastAPI 入口
├── config.py               # 配置管理
├── dependencies.py         # 依赖注入
├── models/
│   ├── __init__.py
│   ├── database.py         # SQLAlchemy 引擎 & Base
│   ├── user.py             # User ORM 模型
│   └── chat_history.py     # ChatHistory ORM 模型
├── schemas/
│   ├── __init__.py
│   ├── user.py             # Pydantic 请求/响应模型
│   └── chat.py
├── routers/
│   ├── __init__.py
│   ├── auth.py             # 认证相关路由
│   ├── users.py            # 用户 CRUD 路由
│   └── ai.py               # AI 相关路由
├── services/
│   ├── __init__.py
│   ├── auth_service.py     # 认证业务逻辑
│   ├── ai_service.py       # AI 模型调用逻辑
│   └── user_service.py     # 用户业务逻辑
├── middleware/
│   ├── __init__.py
│   └── rate_limit.py       # 限流中间件
├── utils/
│   ├── __init__.py
│   └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_auth.py
│   └── test_ai.py
├── alembic/                # 数据库迁移
├── alembic.ini
├── requirements.txt
└── Dockerfile
```

### 5.3 用户认证（JWT）

```python
# routers/auth.py
from fastapi import APIRouter, HTTPException, Depends
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from datetime import datetime, timedelta, timezone
import jwt

router = APIRouter(prefix="/auth", tags=["认证"])
security = HTTPBearer()
SECRET_KEY = "your-secret-key-change-in-production"
ALGORITHM = "HS256"

def create_access_token(user_id: int, expires_delta: timedelta = timedelta(hours=24)):
    payload = {
        "sub": str(user_id),
        "exp": datetime.now(timezone.utc) + expires_delta,
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    """依赖注入：验证 JWT 并返回用户信息"""
    try:
        payload = jwt.decode(
            credentials.credentials, SECRET_KEY, algorithms=[ALGORITHM]
        )
        return {"user_id": int(payload["sub"])}
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token 已过期")
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="无效的 Token")

@router.post("/login")
async def login(username: str, password: str):
    # 实际项目中需要验证用户名密码
    if username == "admin" and password == "admin123":
        token = create_access_token(user_id=1)
        return {"access_token": token, "token_type": "bearer"}
    raise HTTPException(status_code=401, detail="用户名或密码错误")

@router.get("/me")
async def get_me(current_user: dict = Depends(verify_token)):
    return {"user_id": current_user["user_id"]}
```

### 5.4 WebSocket 实时通信

```python
# routers/ws.py — AI 流式输出
from fastapi import APIRouter, WebSocket, WebSocketDisconnect

router = APIRouter()

class ConnectionManager:
    def __init__(self):
        self.active_connections: list[WebSocket] = []

    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)

    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)

    async def broadcast(self, message: str):
        for connection in self.active_connections:
            await connection.send_text(message)

manager = ConnectionManager()

@router.websocket("/ws/chat/{client_id}")
async def websocket_chat(websocket: WebSocket, client_id: str):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            # 模拟 AI 流式输出
            import asyncio
            for word in f"AI回复: {data} -- 这很有趣！".split():
                await websocket.send_text(word)
                await asyncio.sleep(0.1)
            await websocket.send_text("[DONE]")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
```

### 🎯 第五阶段检验标准

- [ ] 能用 FastAPI 搭建 RESTful API 并自动生成文档
- [ ] 掌握项目分层架构（router → service → model）
- [ ] 实现 JWT 认证和权限控制
- [ ] 能通过 WebSocket 实现实时通信

---

### 📝 经济方向例题 — 第五阶段

**例题 5-1：股票行情 RESTful API**

```python
"""
问题：用 FastAPI 实现一个股票行情 API 服务。
要求：
1. GET /api/stocks/quotes — 获取所有股票行情
2. GET /api/stocks/{ticker} — 获取单只股票详情
3. GET /api/stocks/{ticker}/history?days=30 — 历史K线（含分页）
4. POST /api/portfolio/calculate — 计算投资组合指标
5. 使用 Pydantic 做数据校验
"""
from fastapi import FastAPI, HTTPException, Query, Depends
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel, Field, field_validator
from datetime import datetime, timedelta
from typing import Optional
import random
import numpy as np

app = FastAPI(title="股票行情 API", version="1.0.0")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True,
                   allow_methods=["*"], allow_headers=["*"])

# ========== 数据模型 ==========

class StockQuote(BaseModel):
    ticker: str
    name: str
    price: float
    change: float          # 涨跌额
    change_pct: float      # 涨跌幅 %
    volume: int            # 成交量
    high: float            # 今日最高
    low: float             # 今日最低
    open: float            # 开盘价
    prev_close: float      # 昨收

class KLine(BaseModel):
    date: str
    open: float
    close: float
    high: float
    low: float
    volume: int

class PortfolioHolding(BaseModel):
    ticker: str = Field(..., min_length=1, max_length=10)
    shares: int = Field(..., gt=0, description="持股数量")

    @field_validator('ticker')
    @classmethod
    def ticker_must_be_upper(cls, v: str) -> str:
        return v.upper()

class PortfolioRequest(BaseModel):
    holdings: list[PortfolioHolding] = Field(..., min_length=1, max_length=50)
    risk_free_rate: float = Field(0.03, ge=0, le=0.2, description="无风险利率")

class PortfolioResponse(BaseModel):
    total_value: float
    expected_return: float
    volatility: float
    sharpe_ratio: float
    diversification_score: float
    holdings_detail: list[dict]

# ========== 模拟数据 ==========
MOCK_STOCKS = {
    "AAPL": "苹果", "GOOGL": "谷歌", "MSFT": "微软",
    "TSLA": "特斯拉", "NVDA": "英伟达", "BABA": "阿里巴巴",
    "JD": "京东", "PDD": "拼多多", "000001.SZ": "平安银行",
    "600519.SH": "贵州茅台",
}

def generate_quote(ticker: str, name: str) -> StockQuote:
    price = round(random.uniform(50, 2000), 2)
    prev = price * random.uniform(0.95, 1.05)
    change = round(price - prev, 2)
    change_pct = round(change / prev * 100, 2)
    return StockQuote(
        ticker=ticker, name=name,
        price=price, change=change, change_pct=change_pct,
        volume=random.randint(100000, 100000000),
        high=round(price * 1.03, 2), low=round(price * 0.97, 2),
        open=round(prev, 2), prev_close=round(prev, 2),
    )

# ========== 路由 ==========

@app.get("/api/stocks/quotes", response_model=list[StockQuote])
async def get_all_quotes(sort_by: str = Query("change_pct", regex="^(price|change_pct|volume)$")):
    quotes = [generate_quote(ticker, name) for ticker, name in MOCK_STOCKS.items()]
    quotes.sort(key=lambda x: getattr(x, sort_by), reverse=True)
    return quotes

@app.get("/api/stocks/{ticker}", response_model=StockQuote)
async def get_stock_quote(ticker: str):
    name = MOCK_STOCKS.get(ticker.upper())
    if not name:
        raise HTTPException(status_code=404, detail=f"未找到股票: {ticker}")
    return generate_quote(ticker.upper(), name)

@app.get("/api/stocks/{ticker}/history")
async def get_kline(ticker: str, days: int = Query(30, ge=1, le=365),
                    page: int = Query(1, ge=1), page_size: int = Query(10, ge=1, le=100)):
    if ticker.upper() not in MOCK_STOCKS:
        raise HTTPException(404, detail=f"未找到股票: {ticker}")

    # 生成模拟K线
    klines = []
    price = random.uniform(50, 500)
    for i in range(days, 0, -1):
        date = (datetime.now() - timedelta(days=i)).strftime("%Y-%m-%d")
        change = np.random.normal(0.0003, 0.02)
        close = price * (1 + change)
        high = close * (1 + abs(np.random.normal(0, 0.015)))
        low = close * (1 - abs(np.random.normal(0, 0.015)))
        open_price = low + random.random() * (high - low)
        volume = random.randint(100000, 50000000)
        klines.append(KLine(date=date, open=round(open_price, 2), close=round(close, 2),
                            high=round(high, 2), low=round(low, 2), volume=volume))
        price = close

    # 分页
    total = len(klines)
    start = (page - 1) * page_size
    end = start + page_size
    return {"total": total, "page": page, "page_size": page_size, "data": klines[start:end]}

@app.post("/api/portfolio/calculate", response_model=PortfolioResponse)
async def calculate_portfolio(request: PortfolioRequest):
    """计算投资组合：总市值、预期收益、波动率、夏普比率、分散度"""
    # 获取每个持仓的模拟数据
    detail = []
    total_value = 0
    individual_returns = []
    individual_volatilities = []

    for holding in request.holdings:
        price = round(random.uniform(50, 500), 2)
        mv = holding.shares * price
        total_value += mv
        # 模拟预期收益率和波动率
        exp_ret = random.uniform(-0.1, 0.25)
        vol = random.uniform(0.15, 0.50)
        individual_returns.append(exp_ret)
        individual_volatilities.append(vol)
        detail.append({
            "ticker": holding.ticker,
            "shares": holding.shares,
            "price": price,
            "market_value": round(mv, 2),
            "weight": 0,
            "expected_return": f"{exp_ret * 100:.2f}%",
            "volatility": f"{vol * 100:.2f}%",
        })

    # 投资组合指标
    weights = np.array([holding.shares * random.uniform(50, 500) for holding in request.holdings])
    weights = weights / weights.sum()
    portfolio_return = np.dot(weights, individual_returns)
    # 简化波动率计算（实际需要协方差矩阵）
    portfolio_vol = np.sqrt(np.dot(weights**2, np.array(individual_volatilities)**2))
    sharpe = (portfolio_return - request.risk_free_rate) / portfolio_vol if portfolio_vol > 0 else 0

    for i, d in enumerate(detail):
        d["weight"] = f"{weights[i] * 100:.1f}%"

    return PortfolioResponse(
        total_value=round(total_value, 2),
        expected_return=round(portfolio_return, 4),
        volatility=round(portfolio_vol, 4),
        sharpe_ratio=round(sharpe, 4),
        diversification_score=round(1 - np.max(weights), 4),
        holdings_detail=detail,
    )

# 启动: uvicorn main:app --reload
```

---

## <a id="6"></a>第六阶段：数据分析与可视化

### 6.1 NumPy — 数值计算基石

```python
import numpy as np

# ---- 数组创建 ----
arr = np.array([1, 2, 3, 4, 5])
zeros = np.zeros((3, 4))                      # 3x4 全零矩阵
ones = np.ones((2, 3))                         # 2x3 全一矩阵
random_arr = np.random.randn(1000)             # 1000个标准正态分布随机数
range_arr = np.arange(0, 10, 0.5)              # [0, 0.5, 1.0, ..., 9.5]

# ---- 数组运算（向量化，比循环快100倍+）----
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
print(a + b)          # [5, 7, 9]
print(a * b)          # [4, 10, 18]  逐元素相乘
print(a @ b)          # 32          矩阵乘法 / 点积
print(np.dot(a, b))   # 32          同上

# ---- 矩阵操作 ----
matrix = np.array([[1, 2], [3, 4], [5, 6]])
print(matrix.shape)        # (3, 2)
print(matrix.T)            # (2, 3) 转置
print(matrix.reshape(2, 3))  # 重塑

# ---- 广播机制 ----
matrix = np.array([[1, 2, 3], [4, 5, 6]])    # (2, 3)
row_vector = np.array([10, 20, 30])           # (3,)
print(matrix + row_vector)  # 自动广播：[[11,22,33],[14,25,36]]

# ---- 统计运算 ----
data = np.random.randn(10000)
print(f"均值: {data.mean():.4f}, 标准差: {data.std():.4f}")
print(f"中位数: {np.median(data):.4f}")
print(f"95分位数: {np.percentile(data, 95):.4f}")
```

### 6.2 Pandas — 数据处理之王

```python
import pandas as pd
import numpy as np

# ---- 创建 DataFrame ----
df = pd.DataFrame({
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [25, 30, 35, 28],
    "城市": ["北京", "上海", "广州", "深圳"],
    "薪资": [15000, 20000, 18000, 22000],
})

# ---- 基本操作 ----
print(df.head(2))             # 前2行
print(df.describe())          # 数值列统计摘要
print(df.info())              # 数据类型和非空计数
print(df["薪资"].mean())      # 平均薪资

# ---- 条件筛选 ----
high_salary = df[df["薪资"] > 18000]           # 薪资>18000
beijing_young = df[(df["城市"] == "北京") & (df["年龄"] < 30)]

# ---- 排序 ----
df_sorted = df.sort_values("薪资", ascending=False)

# ---- 分组聚合 ----
grouped = df.groupby("城市").agg({
    "薪资": ["mean", "max", "min"],
    "姓名": "count"                       # 每个城市的人数
}).round(2)

# ---- apply 自定义操作 ----
df["薪资等级"] = df["薪资"].apply(lambda x: "高" if x > 18000 else "低")

# ---- 缺失值处理 ----
df.fillna(0, inplace=True)               # 填充缺失值
df.dropna(subset=["薪资"], inplace=True)  # 按列丢弃缺失

# ---- 数据合并 ----
# df_merged = pd.merge(df1, df2, on="user_id", how="left")
# df_concat = pd.concat([df1, df2], axis=0)
```

### 6.3 Matplotlib & Seaborn — 可视化

```python
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import pandas as pd

# 设置中文字体（Windows: SimHei, Mac: Arial Unicode MS）
plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False

# ---- Matplotlib 基础 ----
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# 折线图
axes[0, 0].plot([1, 2, 3, 4], [10, 20, 25, 30], marker='o', color='blue')
axes[0, 0].set_title("折线图")

# 柱状图
axes[0, 1].bar(["A", "B", "C", "D"], [15, 30, 10, 25], color=['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4'])
axes[0, 1].set_title("柱状图")

# 散点图
x = np.random.randn(100)
y = 2 * x + np.random.randn(100) * 0.5
axes[1, 0].scatter(x, y, alpha=0.6, c=y, cmap='viridis')
axes[1, 0].set_title("散点图（含色彩映射）")

# 直方图
axes[1, 1].hist(np.random.randn(1000), bins=30, color='steelblue', edgecolor='white')
axes[1, 1].set_title("直方图")

plt.tight_layout()
# plt.savefig("plots.png", dpi=150, bbox_inches='tight')
# plt.show()

# ---- Seaborn 高级可视化 ----
# 热力图（相关性矩阵）
corr = df.corr(numeric_only=True)
sns.heatmap(corr, annot=True, cmap='coolwarm', center=0)

# 箱线图
sns.boxplot(x='城市', y='薪资', data=df)

# 小提琴图
sns.violinplot(x='城市', y='薪资', data=df)

# pairplot（特征关系矩阵）
sns.pairplot(df.select_dtypes(include=[np.number]))
```

### 6.4 实战：数据清洗 Pipeline

```python
"""
完整的数据清洗流水线 —— 真实项目中 80% 的时间在这里
"""
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.model_selection import train_test_split

def clean_categorical(df: pd.DataFrame, col: str) -> pd.DataFrame:
    """清洗分类变量：去空格、统一大小写"""
    df[col] = df[col].str.strip().str.lower()
    return df

def handle_outliers(df: pd.DataFrame, col: str, method: str = "iqr") -> pd.DataFrame:
    """处理异常值"""
    if method == "iqr":
        Q1 = df[col].quantile(0.25)
        Q3 = df[col].quantile(0.75)
        IQR = Q3 - Q1
        lower, upper = Q1 - 1.5 * IQR, Q3 + 1.5 * IQR
        df = df[(df[col] >= lower) & (df[col] <= upper)]
    return df

def preprocess_pipeline(df: pd.DataFrame, target_col: str):
    """完整预处理流水线"""
    # 1. 去掉重复行
    df = df.drop_duplicates()

    # 2. 处理缺失值
    for col in df.columns:
        if df[col].dtype in [np.float64, np.int64]:
            df[col] = df[col].fillna(df[col].median())  # 数值列用中位数
        else:
            df[col] = df[col].fillna(df[col].mode()[0] if not df[col].mode().empty else "Unknown")

    # 3. 分类变量编码
    for col in df.select_dtypes(include=['object']).columns:
        if col != target_col:
            df[col] = LabelEncoder().fit_transform(df[col].astype(str))

    # 4. 特征和目标分离
    X = df.drop(columns=[target_col])
    y = df[target_col]

    # 5. 标准化
    scaler = StandardScaler()
    X_scaled = scaler.fit_transform(X)

    # 6. 训练集测试集划分
    X_train, X_test, y_train, y_test = train_test_split(
        X_scaled, y, test_size=0.2, random_state=42
    )

    return X_train, X_test, y_train, y_test, scaler
```

### 🎯 第六阶段检验标准

- [ ] 能用 NumPy 进行向量化运算替代 Python 循环
- [ ] 掌握 Pandas 的 groupby、merge、apply 等核心操作
- [ ] 能用 Matplotlib/Seaborn 绘制专业的数据分析图表
- [ ] 能独立完成从原始数据到建模数据的完整预处理

---

### 📝 经济方向例题 — 第六阶段

**例题 6-1：宏观经济指标分析**

```python
"""
问题：读取中美宏观经济数据（GDP增速、CPI、失业率、PMI），
完成数据清洗、相关性分析、可视化，并给出简要分析结论。
"""
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

plt.rcParams['font.sans-serif'] = ['SimHei']
plt.rcParams['axes.unicode_minus'] = False

# 模拟2014-2025年宏观数据
np.random.seed(42)
years = list(range(2014, 2026))
n = len(years)

macro_data = pd.DataFrame({
    "年份": years,
    # 中国数据
    "中国_GDP增速": [7.4, 7.0, 6.8, 6.9, 6.7, 6.0, 2.2, 8.4, 3.0, 5.2, 5.0, 4.8],
    "中国_CPI":     [2.0, 1.4, 2.0, 1.6, 2.1, 2.9, 2.5, 0.9, 2.0, 0.2, 0.3, 0.1],
    "中国_PMI":     [50.2, 49.7, 50.3, 51.6, 50.9, 49.4, 52.1, 50.9, 49.3, 50.8, 50.1, 50.5],
    # 美国数据
    "美国_GDP增速": [2.5, 2.9, 1.7, 2.2, 3.0, 2.5, -2.2, 5.8, 2.1, 2.5, 2.7, 2.3],
    "美国_CPI":     [1.6, 0.1, 1.3, 2.1, 2.4, 1.8, 1.2, 4.7, 8.0, 4.1, 3.4, 3.0],
    "美国_失业率":  [6.2, 5.3, 4.9, 4.4, 3.9, 3.7, 8.1, 5.4, 3.6, 3.5, 4.0, 4.1],
})

# ---- 数据分析 ----
print("=" * 60)
print("宏观经济数据概览")
print("=" * 60)
print(macro_data.describe().round(2))

# 相关性热力图
corr_cols = [c for c in macro_data.columns if c != "年份"]
corr_matrix = macro_data[corr_cols].corr()

fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# 子图1: GDP增速趋势对比
ax = axes[0, 0]
ax.plot(macro_data["年份"], macro_data["中国_GDP增速"], 'o-', color='#e63946',
        linewidth=2, markersize=6, label="中国GDP增速(%)")
ax.plot(macro_data["年份"], macro_data["美国_GDP增速"], 's-', color='#1d3557',
        linewidth=2, markersize=6, label="美国GDP增速(%)")
ax.axhline(y=0, color='black', linestyle='-', linewidth=0.5)
ax.set_xlabel("年份")
ax.set_ylabel("GDP增速 (%)")
ax.set_title("中美GDP增速对比 (2014-2025)")
ax.legend()
ax.grid(True, alpha=0.3)

# 子图2: CPI对比
ax = axes[0, 1]
ax.bar(macro_data["年份"] - 0.2, macro_data["中国_CPI"], width=0.35,
       color='#e63946', alpha=0.8, label='中国CPI')
ax.bar(macro_data["年份"] + 0.2, macro_data["美国_CPI"], width=0.35,
       color='#1d3557', alpha=0.8, label='美国CPI')
ax.set_xlabel("年份")
ax.set_ylabel("CPI (%)")
ax.set_title("中美CPI对比")
ax.legend()
ax.grid(True, alpha=0.3, axis='y')

# 子图3: 相关性热力图
ax = axes[1, 0]
sns.heatmap(corr_matrix, annot=True, cmap='RdBu_r', center=0,
            vmin=-1, vmax=1, fmt='.2f', ax=ax, cbar_kws={'shrink': 0.8})
ax.set_title("宏观经济指标相关系数矩阵")

# 子图4: 中国GDP增速 vs 美国失业率 散点图
ax = axes[1, 1]
ax.scatter(macro_data["中国_GDP增速"], macro_data["美国_失业率"],
           c=macro_data["年份"], cmap='coolwarm', s=100, edgecolors='black', linewidth=0.5)
for i, year in enumerate(macro_data["年份"]):
    ax.annotate(str(year), (macro_data["中国_GDP增速"].iloc[i],
               macro_data["美国_失业率"].iloc[i]), fontsize=8, ha='center', va='bottom')
ax.set_xlabel("中国GDP增速 (%)")
ax.set_ylabel("美国失业率 (%)")
ax.set_title("中国GDP增速 vs 美国失业率")
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig("macro_economic_analysis.png", dpi=150, bbox_inches='tight')
print("图表已保存至 macro_economic_analysis.png")
```

**例题 6-2：股票技术指标计算与回测**

```python
"""
问题：给定股票历史数据，计算常用技术指标（MA/S、MACD、RSI），
并基于双均线交叉策略做简单回测。
"""
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# 生成模拟股票数据（365个交易日）
np.random.seed(123)
dates = pd.date_range(start="2025-01-01", periods=365, freq="B")

prices = [100.0]
for _ in range(len(dates) - 1):
    daily_ret = np.random.normal(0.0003, 0.018)
    prices.append(prices[-1] * (1 + daily_ret))

df = pd.DataFrame({"date": dates, "close": np.round(prices, 2)})
df.set_index("date", inplace=True)
df["high"] = df["close"] * (1 + abs(np.random.normal(0, 0.01, len(df))))
df["low"] = df["close"] * (1 - abs(np.random.normal(0, 0.01, len(df))))
df["volume"] = np.random.randint(5000000, 50000000, len(df))

# ---- 1. 计算移动平均线 ----
df["MA_5"] = df["close"].rolling(window=5).mean()
df["MA_20"] = df["close"].rolling(window=20).mean()
df["MA_60"] = df["close"].rolling(window=60).mean()

# ---- 2. 计算 MACD ----
exp12 = df["close"].ewm(span=12, adjust=False).mean()
exp26 = df["close"].ewm(span=26, adjust=False).mean()
df["MACD_DIF"] = exp12 - exp26
df["MACD_DEA"] = df["MACD_DIF"].ewm(span=9, adjust=False).mean()
df["MACD_BAR"] = 2 * (df["MACD_DIF"] - df["MACD_DEA"])

# ---- 3. 计算 RSI (14日) ----
delta = df["close"].diff()
gain = delta.where(delta > 0, 0.0)
loss = -delta.where(delta < 0, 0.0)
avg_gain = gain.rolling(14).mean()
avg_loss = loss.rolling(14).mean()
rs = avg_gain / (avg_loss + 1e-10)
df["RSI"] = 100 - (100 / (1 + rs))

# ---- 4. 双均线交叉策略回测 ----
df["signal"] = 0  # 0=空仓, 1=持仓
df.loc[df["MA_5"] > df["MA_20"], "signal"] = 1

# 日收益率
df["daily_return"] = df["close"].pct_change()
df["strategy_return"] = df["daily_return"] * df["signal"].shift(1)

# 累计收益率
df["cum_market"] = (1 + df["daily_return"]).cumprod()
df["cum_strategy"] = (1 + df["strategy_return"]).cumprod()

# ---- 策略评估 ----
total_days = len(df)
trade_days = df["signal"].diff().abs().sum()  # 信号变化即交易
win_rate = (df["strategy_return"].dropna() > 0).mean()

# 年化指标
ann_return_market = (df["cum_market"].iloc[-1] ** (252 / total_days) - 1) * 100
ann_return_strategy = (df["cum_strategy"].iloc[-1] ** (252 / total_days) - 1) * 100
ann_vol = df["strategy_return"].std() * np.sqrt(252) * 100
max_drawdown = ((df["cum_strategy"] / df["cum_strategy"].cummax() - 1).min()) * 100
sharpe = (ann_return_strategy - 3) / ann_vol if ann_vol > 0 else 0  # 假设无风险利率3%

print("=" * 50)
print("双均线交叉策略回测报告 (MA5 × MA20)")
print("=" * 50)
print(f"市场年化收益率: {ann_return_market:.2f}%")
print(f"策略年化收益率: {ann_return_strategy:.2f}%")
print(f"年化波动率:     {ann_vol:.2f}%")
print(f"夏普比率:       {sharpe:.2f}")
print(f"最大回撤:       {max_drawdown:.2f}%")
print(f"胜率:           {win_rate * 100:.1f}%")
print(f"交易次数:       {int(trade_days)}")

# ---- 可视化 ----
fig, axes = plt.subplots(3, 1, figsize=(14, 12), sharex=True)

# 子图1: K线 + 均线 + 买卖信号
ax = axes[0]
ax.plot(df.index, df["close"], color='#333333', linewidth=0.8, alpha=0.5, label='Close')
ax.plot(df.index, df["MA_5"], color='#e63946', linewidth=1.5, label='MA5')
ax.plot(df.index, df["MA_20"], color='#1d3557', linewidth=1.5, label='MA20')
ax.plot(df.index, df["MA_60"], color='#718355', linewidth=0.8, alpha=0.5, label='MA60')
# 标记买卖点
buy_signals = df[(df["signal"] == 1) & (df["signal"].shift(1) == 0)]
sell_signals = df[(df["signal"] == 0) & (df["signal"].shift(1) == 1)]
ax.scatter(buy_signals.index, buy_signals["close"], color='red', marker='^',
           s=80, zorder=5, label=f'买入({len(buy_signals)})')
ax.scatter(sell_signals.index, sell_signals["close"], color='green', marker='v',
           s=80, zorder=5, label=f'卖出({len(sell_signals)})')
ax.set_ylabel("价格")
ax.set_title("双均线交叉策略 (MA5/MA20)")
ax.legend(loc='upper left', ncol=2, fontsize=8)
ax.grid(True, alpha=0.2)

# 子图2: MACD
ax = axes[1]
ax.bar(df.index, df["MACD_BAR"], color=np.where(df["MACD_BAR"] >= 0, '#ff6b6b', '#2a9d8f'),
       width=0.8, alpha=0.6, label='MACD柱')
ax.plot(df.index, df["MACD_DIF"], color='#e63946', linewidth=1, label='DIF')
ax.plot(df.index, df["MACD_DEA"], color='#1d3557', linewidth=1, label='DEA')
ax.axhline(y=0, color='black', linewidth=0.5)
ax.set_ylabel("MACD")
ax.legend(loc='upper left', fontsize=8)
ax.grid(True, alpha=0.2)

# 子图3: 累计收益率对比 + RSI
ax3 = axes[2]
ax3.plot(df.index, (df["cum_market"] - 1) * 100, color='gray', linewidth=1.5, alpha=0.7, label='买入持有')
ax3.plot(df.index, (df["cum_strategy"] - 1) * 100, color='#e63946', linewidth=2, label='双均线策略')
ax3.fill_between(df.index, 0, (df["cum_strategy"] - df["cum_market"]) * 100,
                 alpha=0.2, color=np.where(df["cum_strategy"] >= df["cum_market"], '#e63946', '#2a9d8f'),
                 label='超额收益')
ax3.set_ylabel("累计收益率 (%)")
ax3.set_xlabel("日期")
ax3.legend(loc='upper left', fontsize=8)
ax3.grid(True, alpha=0.2)

plt.tight_layout()
plt.savefig("technical_analysis_backtest.png", dpi=150)
print("图表已保存至 technical_analysis_backtest.png")
```

**例题 6-3：投资组合优化（Markowitz 均值-方差模型）**

```python
"""
问题：给定5只股票的历史日收益率数据，用 Markowitz 均值-方差模型
找到有效前沿（Efficient Frontier），计算：
1. 最小方差组合
2. 最大夏普比率组合（切线组合）
3. 有效前沿可视化
"""
import numpy as np
from scipy.optimize import minimize
import matplotlib.pyplot as plt

def portfolio_stats(weights: np.ndarray, returns: np.ndarray, risk_free: float = 0.03):
    """计算组合的年化收益、波动率、夏普比率"""
    # 年化
    ann_ret = np.dot(weights, returns.mean(axis=0)) * 252
    cov_matrix = np.cov(returns, rowvar=False) * 252
    ann_vol = np.sqrt(weights @ cov_matrix @ weights)
    sharpe = (ann_ret - risk_free) / ann_vol if ann_vol > 0 else 0
    return ann_ret, ann_vol, sharpe

# ---- 生成5只股票的模拟日收益率（252天）----
np.random.seed(42)
n_assets = 5
n_days = 252
# 不同的预期收益和波动率
true_ann_ret = np.array([0.08, 0.12, 0.18, -0.05, 0.25])
true_ann_vol = np.array([0.15, 0.22, 0.35, 0.12, 0.45])
corr_matrix = np.array([
    [1.0,  0.5,  0.3, -0.1, 0.2],
    [0.5,  1.0,  0.4, -0.2, 0.3],
    [0.3,  0.4,  1.0,  0.0, 0.5],
    [-0.1, -0.2, 0.0,  1.0,-0.1],
    [0.2,  0.3,  0.5, -0.1, 1.0],
])
# Cholesky 分解生成相关样本
L = np.linalg.cholesky(np.diag(true_ann_vol / np.sqrt(252)) @ corr_matrix @ np.diag(true_ann_vol / np.sqrt(252)))
daily_returns = np.random.randn(n_days, n_assets) @ L.T + true_ann_ret / 252

asset_names = ["沪深300ETF", "科技龙头", "医药健康", "国债ETF", "半导体"]

# ---- 优化函数 ----
def min_variance(returns):
    """最小方差组合"""
    n = returns.shape[1]
    constraints = [{'type': 'eq', 'fun': lambda w: np.sum(w) - 1}]
    bounds = [(0, 1) for _ in range(n)]
    result = minimize(
        lambda w: np.sqrt(w @ np.cov(returns, rowvar=False) * 252 @ w),
        np.ones(n) / n, method='SLSQP', bounds=bounds, constraints=constraints
    )
    return result.x

def max_sharpe(returns, risk_free=0.03):
    """最大夏普比率组合"""
    n = returns.shape[1]
    constraints = [{'type': 'eq', 'fun': lambda w: np.sum(w) - 1}]
    bounds = [(0, 1) for _ in range(n)]

    def neg_sharpe(w):
        ret, vol, _ = portfolio_stats(w, returns, risk_free)
        return -(ret - risk_free) / (vol + 1e-10)

    result = minimize(neg_sharpe, np.ones(n) / n, method='SLSQP', bounds=bounds, constraints=constraints)
    return result.x

# 执行优化
w_min_var = min_variance(daily_returns)
w_max_sharpe = max_sharpe(daily_returns)

# 生成有效前沿（随机组合）
n_portfolios = 10000
weights_random = np.random.dirichlet(np.ones(n_assets), n_portfolios)
frontier = np.array([portfolio_stats(w, daily_returns) for w in weights_random])

# 打印结果
print("=" * 56)
print("Markowitz 投资组合优化结果")
print("=" * 56)

print("\n--- 最小方差组合 ---")
for name, w in zip(asset_names, w_min_var):
    print(f"  {name}: {w*100:.1f}%")
ret, vol, _ = portfolio_stats(w_min_var, daily_returns)
print(f"  预期年化收益: {ret*100:.2f}%  年化波动率: {vol*100:.2f}%")

print("\n--- 最大夏普比率组合（切线组合）---")
for name, w in zip(asset_names, w_max_sharpe):
    print(f"  {name}: {w*100:.1f}%")
ret, vol, sharpe = portfolio_stats(w_max_sharpe, daily_returns)
print(f"  预期年化收益: {ret*100:.2f}%  年化波动率: {vol*100:.2f}%  夏普比率: {sharpe:.2f}")

# 可视化有效前沿
plt.figure(figsize=(12, 8))
sc = plt.scatter(frontier[:, 1] * 100, frontier[:, 0] * 100,
                 c=frontier[:, 2], cmap='RdYlGn', alpha=0.5, s=3, edgecolors='none')
plt.colorbar(sc, label='夏普比率')

# 标记优化组合
ret_mv, vol_mv, _ = portfolio_stats(w_min_var, daily_returns)
plt.scatter(vol_mv * 100, ret_mv * 100, marker='*', color='blue', s=300,
            edgecolors='black', linewidth=1, zorder=10, label='最小方差组合')
ret_ms, vol_ms, sharpe_ms = portfolio_stats(w_max_sharpe, daily_returns)
plt.scatter(vol_ms * 100, ret_ms * 100, marker='*', color='red', s=300,
            edgecolors='black', linewidth=1, zorder=10, label='最大夏普比率组合')

# 标注个股权重
for i, name in enumerate(asset_names):
    single_ret, single_vol, _ = portfolio_stats(np.eye(n_assets)[i], daily_returns)
    plt.scatter(single_vol * 100, single_ret * 100, color='black', s=80,
                zorder=5)
    plt.annotate(name, (single_vol * 100, single_ret * 100),
                 textcoords="offset points", xytext=(8, 0), fontsize=10)

plt.xlabel("年化波动率 (%)")
plt.ylabel("年化收益率 (%)")
plt.title("有效前沿 / Efficient Frontier")
plt.legend()
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("efficient_frontier.png", dpi=150)
print("\n图表已保存至 efficient_frontier.png")
```

---

## <a id="7"></a>第七阶段：机器学习入门

### 7.1 Scikit-learn 核心工作流

```python
"""
机器学习项目标准流水线：
数据 → 预处理 → 划分 → 训练 → 评估 → 调参 → 部署
"""
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.metrics import (accuracy_score, precision_score, recall_score,
                             f1_score, classification_report, confusion_matrix, roc_auc_score)
from sklearn.model_selection import GridSearchCV, cross_val_score

# 假设已经完成数据预处理
# X_train, X_test, y_train, y_test 已就绪

# ---- 训练多个模型并对比 ----
models = {
    "LogisticRegression": LogisticRegression(max_iter=1000),
    "RandomForest": RandomForestClassifier(n_estimators=100),
    "SVM": SVC(kernel='rbf', probability=True),
}

results = []
for name, model in models.items():
    # 交叉验证
    cv_scores = cross_val_score(model, X_train, y_train, cv=5, scoring='accuracy')

    # 训练模型
    model.fit(X_train, y_train)

    # 预测
    y_pred = model.predict(X_test)
    y_proba = model.predict_proba(X_test)[:, 1] if hasattr(model, 'predict_proba') else None

    results.append({
        "模型": name,
        "CV均值": cv_scores.mean(),
        "准确率": accuracy_score(y_test, y_pred),
        "精确率": precision_score(y_test, y_pred, average='weighted'),
        "召回率": recall_score(y_test, y_pred, average='weighted'),
        "F1分数": f1_score(y_test, y_pred, average='weighted'),
    })

# 结果汇总
results_df = pd.DataFrame(results).sort_values("F1分数", ascending=False)
print(results_df.to_string(index=False))

# ---- 混淆矩阵 ----
cm = confusion_matrix(y_test, y_pred)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')

# ---- 特征重要性 ----
if hasattr(models["RandomForest"], "feature_importances_"):
    importances = models["RandomForest"].feature_importances_
    feature_importance_df = pd.DataFrame({
        "特征": feature_names,
        "重要性": importances
    }).sort_values("重要性", ascending=False)
    print(feature_importance_df)
```

### 7.2 超参数调优

```python
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV

# ---- 网格搜索 ----
param_grid = {
    'n_estimators': [100, 200, 500],
    'max_depth': [10, 20, None],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4],
}

grid_search = GridSearchCV(
    RandomForestClassifier(random_state=42),
    param_grid,
    cv=5,
    scoring='f1_weighted',
    n_jobs=-1,          # 使用全部 CPU 核心
    verbose=2,
)
grid_search.fit(X_train, y_train)

print(f"最佳参数: {grid_search.best_params_}")
print(f"最佳分数: {grid_search.best_score_:.4f}")

best_model = grid_search.best_estimator_

# ---- 随机搜索（大数据集更高效）----
random_search = RandomizedSearchCV(
    RandomForestClassifier(random_state=42),
    param_grid,
    n_iter=20,          # 随机尝试20组参数
    cv=5,
    scoring='f1_weighted',
    n_jobs=-1,
    random_state=42,
)
random_search.fit(X_train, y_train)
```

### 7.3 常用算法速查表

| 算法 | 适用场景 | 关键参数 |
|------|----------|----------|
| **LinearRegression** | 连续值预测 | `fit_intercept` |
| **LogisticRegression** | 二分类 | `C`, `penalty`, `max_iter` |
| **DecisionTree** | 分类/回归（可解释性强） | `max_depth`, `min_samples_split` |
| **RandomForest** | 分类/回归（万能基线） | `n_estimators`, `max_depth` |
| **XGBoost/LightGBM** | 表格数据分类/回归 | `n_estimators`, `learning_rate`, `max_depth` |
| **SVM** | 小样本高维分类 | `C`, `kernel`, `gamma` |
| **KMeans** | 无监督聚类 | `n_clusters` |
| **PCA** | 降维 | `n_components` |
| **IsolationForest** | 异常检测 | `contamination` |

### 7.4 模型保存与加载

```python
import joblib
import pickle
import json

# ---- joblib（推荐，支持大数组）----
joblib.dump(best_model, "model.pkl")
joblib.dump(scaler, "scaler.pkl")

# 加载
model = joblib.load("model.pkl")
scaler = joblib.load("scaler.pkl")

# ---- 模型元数据 ----
metadata = {
    "model_type": "RandomForestClassifier",
    "feature_names": list(feature_names),
    "target_name": target_col,
    "metrics": {"f1": 0.92, "accuracy": 0.91},
    "created_at": "2026-05-21",
}
with open("model_metadata.json", "w", encoding="utf-8") as f:
    json.dump(metadata, f, ensure_ascii=False, indent=2)
```

### 🎯 第七阶段检验标准

- [ ] 掌握 train/val/test 数据划分原则
- [ ] 理解过拟合/欠拟合并能通过交叉验证诊断
- [ ] 能对比 3+ 种模型并选出最优方案
- [ ] 掌握 GridSearchCV / RandomizedSearchCV 调参

---

### 📝 经济方向例题 — 第七阶段

> 机器学习在金融经济领域有着极其广泛的应用。下面三道例题分别对应**信用风险评估**、**资产定价**和**客户流失预警**——这也是银行、券商和保险行业最核心的三个 ML 场景。每个案例都包含了完整的从数据到模型的流水线，你可以直接套用到真实业务中。

**例题 7-1：个人信用评分卡（信用卡违约预测）**

```
💡 业务背景：
   银行在发放信用卡时，需要评估申请人的违约风险。一个好的信用评分模型
   每年能为银行减少数千万元的坏账损失。

🎯 核心挑战：
   · 数据严重不平衡——违约通常是少数（约 6%~10%）
   · 特征维度高且类型混杂——收入（连续）、房产（分类）、逾期次数（计数）
   · 模型必须有可解释性——监管机构要求银行能解释"为什么拒绝这笔贷款"
   · 核心评估指标：ROC-AUC 和 KS 值（风控行业标准）
```

```python
"""
完整信用评分卡开发流程：
数据清洗 → 特征工程 → 模型训练 → 评估 → 特征重要性分析

这个流水线的每一步都是行业标准做法，理解背后的"为什么"
比记住 API 调用重要得多。
"""
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score, classification_report, confusion_matrix, roc_curve
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt
import seaborn as sns

# ===================================================================
# 步骤 1：生成模拟信用数据（实际项目中替换为真实脱敏数据）
# 这里我们模拟了 5000 条记录，每条有 10+ 个特征
# ===================================================================
np.random.seed(42)
n_samples = 5000

data = pd.DataFrame({
    "收入": np.random.lognormal(mean=10.5, sigma=0.6, size=n_samples),
    # ↑ 收入通常呈对数正态分布——极少数人收入极高
    "负债比": np.clip(np.random.normal(0.35, 0.2, n_samples), 0, 1.5),
    # ↑ 负债收入比，>43% 在美国被认为是高风险信号
    "逾期30天次数": np.random.poisson(lam=0.5, size=n_samples),
    "逾期60天次数": np.random.poisson(lam=0.15, size=n_samples),
    "逾期90天次数": np.random.poisson(lam=0.05, size=n_samples),
    # ↑ 逾期次数是信用风险的最强预测因子——多次逾期 = 高危
    "年龄": np.random.normal(40, 12, n_samples).astype(int).clip(18, 75),
    "工作年限": np.random.exponential(scale=8, size=n_samples).clip(0, 45).astype(int),
    "房产": np.random.binomial(1, 0.4, n_samples),  # 0=无房 1=有房
    "已有贷款数": np.random.poisson(lam=2, size=n_samples),
    "信用卡额度使用率": np.clip(np.random.normal(0.4, 0.35, n_samples), 0, 1),
    # ↑ 额度使用率过高说明现金流紧张，是危险信号
})

# ===================================================================
# 步骤 2：构造目标变量"违约"
# 用 logit 函数把各种特征组合成违约概率，模拟真实违约规律
# ===================================================================
logit = (-3.0
         - 0.5 * np.log(data["收入"])      # 收入越高，违约率越低
         + 3.0 * data["负债比"]             # 负债比越高，违约率越高 ← 权重很大
         + 0.8 * data["逾期30天次数"]       # 逾期 → 违约
         + 1.5 * data["逾期60天次数"]       # 严重逾期 → 高违约
         + 2.5 * data["逾期90天次数"]       # 极度逾期 → 极高违约
         - 0.03 * data["年龄"]              # 年龄越大，越稳定
         - 0.15 * data["工作年限"]          # 工作越久，违约越低
         - 0.4 * data["房产"]               # 有房 → 违约低（有资产背书）
         + 0.5 * data["信用卡额度使用率"]     # 额度紧张 → 高风险
         + np.random.normal(0, 0.5, n_samples))
# 设定约 8% 为违约（即 logit 最高的 8% 标记为违约）
data["违约"] = (logit > np.percentile(logit, 92)).astype(int)

print(f"📊 数据集概览:")
print(f"   总样本数: {len(data):,}")
print(f"   违约样本: {data['违约'].sum():,} ({data['违约'].mean()*100:.1f}%)")
print(f"   正常样本: {(1-data['违约']).sum():,}")

# ---- 特征工程：让模型"看到"更多信息 ----
# 创建交叉特征（特征交互）
data["负债收入比_逾期交互"] = data["负债比"] * data["逾期30天次数"]
data["收入对数"] = np.log1p(data["收入"])  # log 变换使分布更正常
data["年龄分箱"] = pd.cut(data["年龄"], bins=[18, 25, 35, 50, 65, 80],
                        labels=[1, 2, 3, 4, 5])

# 选择建模特征
feature_cols = ["收入对数", "负债比", "逾期30天次数", "逾期60天次数", "逾期90天次数",
                "年龄", "工作年限", "房产", "已有贷款数", "信用卡额度使用率",
                "负债收入比_逾期交互", "年龄分箱"]

X = data[feature_cols].copy()
y = data["违约"]

# ---- 数据划分（分层抽样，关键！保证训练集和测试集的违约率一致）----
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 标准化：让所有特征处于同一尺度
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# ---- 模型对比：选最合适的，而不是最复杂的 ----
models = {
    "逻辑回归":
        LogisticRegression(max_iter=2000, class_weight='balanced'),
    "随机森林":
        RandomForestClassifier(n_estimators=200, max_depth=8, class_weight='balanced', random_state=42),
    "GBDT":
        GradientBoostingClassifier(n_estimators=200, max_depth=5, learning_rate=0.05, random_state=42),
}

results = {}
for name, model in models.items():
    # 5折交叉验证 — 保证评估的稳定性
    cv_scores = cross_val_score(model, X_train_scaled, y_train, cv=5, scoring='roc_auc')
    model.fit(X_train_scaled, y_train)
    y_prob = model.predict_proba(X_test_scaled)[:, 1]
    auc = roc_auc_score(y_test, y_prob)

    # KS 统计量（风控核心指标，衡量模型区分好坏客户的能力）
    sorted_indices = np.argsort(y_prob)[::-1]
    y_sorted = y_test.values[sorted_indices]
    n_pos = y_sorted.sum()
    n_neg = len(y_sorted) - n_pos
    cum_pos = np.cumsum(y_sorted) / n_pos   # 正样本累计占比
    cum_neg = np.cumsum(1 - y_sorted) / n_neg  # 负样本累计占比
    ks = np.max(np.abs(cum_pos - cum_neg))

    results[name] = {
        "CV_AUC_均值": cv_scores.mean(),
        "CV_AUC_标准差": cv_scores.std(),
        "Test_AUC": auc,
        "KS值": ks,
        "model": model,
        "y_prob": y_prob,
    }
    print(f"{name:10s} | AUC={auc:.4f} | CV={cv_scores.mean():.4f}±{cv_scores.std():.4f} | KS={ks:.4f}")

# 找出最佳模型
best_name = max(results, key=lambda k: results[k]["KS值"])
print(f"\n🏆 最佳模型: {best_name} (KS={results[best_name]['KS值']:.4f})")
# 行业标准：KS > 0.3 可用，KS > 0.45 优秀
if results[best_name]["KS值"] > 0.45:
    print("   ✅ KS 值优秀，模型可以上线使用")
elif results[best_name]["KS值"] > 0.3:
    print("   ⚠️ KS 值一般，建议继续优化特征")
else:
    print("   ❌ KS 值偏低，模型区分能力不足")

# ---- 特征重要性（让你理解模型"在想什么"）----
rf_model = models["随机森林"]
importances = rf_model.feature_importances_
feat_imp_df = pd.DataFrame({"特征": feature_cols, "重要性": importances})
feat_imp_df = feat_imp_df.sort_values("重要性", ascending=False)
print(f"\n📈 Top 5 最重要特征:")
for i, row in feat_imp_df.head(5).iterrows():
    print(f"   {row['特征']}: {row['重要性']:.4f}")
```

**例题 7-2：房价预测（回归任务）**

```
💡 业务背景：
   房产估价是金融机构发放抵押贷款前的必备环节。估价过高→银行风险暴露，
   估价过低→客户不满。精准估价直接关系到数十亿贷款组合的安全。

🎯 核心挑战：
   · 房价呈右偏分布——少数豪宅拉高均值，需 log 变换
   · 特征类型混杂——面积（连续）、装修等级（分类）、学区（二值）
   · 区域效应——同一小区的房价高度相关
   · 缺失值需谨慎处理——"没有泳池"和"数据缺失"含义不同
```

```python
from sklearn.linear_model import Ridge, Lasso
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

np.random.seed(88)
n = 3000

# 模拟房产数据
house_data = pd.DataFrame({
    "面积_m2": np.random.lognormal(mean=4.8, sigma=0.5, size=n),
    "卧室数": np.random.choice([1, 2, 3, 4, 5], size=n, p=[0.05, 0.20, 0.40, 0.25, 0.10]),
    "卫生间数": np.random.choice([1, 1.5, 2, 2.5, 3], size=n, p=[0.1, 0.2, 0.35, 0.2, 0.15]),
    "房龄": np.random.exponential(scale=15, size=n).clip(0, 60).astype(int),
    "地段评分": np.random.choice([1, 2, 3, 4, 5], size=n, p=[0.05, 0.15, 0.35, 0.30, 0.15]),
    "距地铁_m": np.random.exponential(scale=1000, size=n).clip(50, 5000).astype(int),
    "学区": np.random.binomial(1, 0.35, n),
    "装修": np.random.choice(["毛坯", "简装", "精装", "豪装"], size=n, p=[0.1, 0.3, 0.45, 0.15]),
    "楼层类型": np.random.choice(["低层", "中层", "高层"], size=n, p=[0.3, 0.4, 0.3]),
})

# 构造房价（非线性公式更贴近现实）
log_price = (10.5
             + 0.8 * np.log(house_data["面积_m2"])         # 面积对价格的影响是对数关系（边际递减）
             + 0.15 * house_data["卧室数"]
             + 0.12 * house_data["卫生间数"]
             - 0.008 * house_data["房龄"]                  # 房龄每年贬值约 0.8%
             + 0.3 * house_data["地段评分"]                 # 地段是最大影响因素之一
             - 0.00005 * house_data["距地铁_m"]             # 距离地铁越远价格越低
             + 0.18 * house_data["学区"]                    # 学区房溢价明显
             + np.where(house_data["装修"] == "毛坯", -0.15, 0)
             + np.where(house_data["装修"] == "豪装", 0.15, 0)
             + np.where(house_data["楼层类型"] == "中层", 0.05, 0)
             + np.where(house_data["楼层类型"] == "高层", -0.03, 0)
             + np.random.normal(0, 0.15, n))
house_data["房价_万"] = np.exp(log_price) / 10000

print(f"🏠 房价分析:")
print(f"   最低价: ¥{house_data['房价_万'].min():.0f}万")
print(f"   中位数: ¥{house_data['房价_万'].median():.0f}万")
print(f"   最高价: ¥{house_data['房价_万'].max():.0f}万")
print(f"   均值:   ¥{house_data['房价_万'].mean():.0f}万")
print(f"   (均值 > 中位数 → 右偏分布，少数豪宅拉高了均值)")

# ---- 特征工程 ----
house_df = pd.get_dummies(house_data, columns=["装修", "楼层类型"], drop_first=True)
house_df["面积_房龄比"] = house_df["面积_m2"] / (house_df["房龄"] + 1)
house_df["卧室_卫生间比"] = house_df["卧室数"] / house_df["卫生间数"].replace(0, 1)

# 目标变量做 log 变换 → 使分布接近正态，模型训练更稳定
target = np.log1p(house_data["房价_万"])

feature_names = [col for col in house_df.columns
                 if col not in ["房价_万", "每平米价格"]]
X = house_df[feature_names]
y = target

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# ---- 四种模型同台竞技 ----
reg_models = {
    "Ridge回归": Ridge(alpha=1.0),
    "Lasso回归": Lasso(alpha=0.01),
    "随机森林": RandomForestRegressor(n_estimators=300, max_depth=15, random_state=42),
    "GBRT": GradientBoostingRegressor(n_estimators=300, max_depth=5,
                                       learning_rate=0.05, random_state=42),
}

print(f"\n{'模型':12s} | {'MAE(万)':>8s} | {'RMSE(万)':>8s} | {'R²':>8s} | {'MAPE':>8s}")
print("-" * 55)
for name, model in reg_models.items():
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)
    # 反 log 变换（重要！否则误差单位不对）
    y_test_origin = np.expm1(y_test)
    y_pred_origin = np.expm1(y_pred)

    mae = mean_absolute_error(y_test_origin, y_pred_origin)
    rmse = np.sqrt(mean_squared_error(y_test_origin, y_pred_origin))
    r2 = r2_score(y_test, y_pred)
    mape = np.mean(np.abs((y_test_origin - y_pred_origin) / (y_test_origin + 1e-6))) * 100
    print(f"{name:12s} | {mae:8.1f} | {rmse:8.1f} | {r2:8.4f} | {mape:7.1f}%")
```

**例题 7-3：客户流失预警**

```
💡 业务背景：
   某券商/银行发现客户在逐步流失。挽留一个老客户的成本仅为获取新客户的1/5。
   精准识别有流失风险的客户，让客户经理提前介入挽留，是金融机构
   CRM（客户关系管理）系统的核心功能。

🎯 核心挑战：
   · 流失标签天然不平衡（通常只有 10%~20% 的客户会流失）
   · 行为特征比静态特征更重要——"最近不登录"比"年龄大"更能预测流失
   · 需要给出流失概率（而不仅是 0/1），方便按风险等级分批挽留
   · 评估时更关注 PR 曲线而不是 ROC 曲线（因为正样本稀疏）
```

```python
np.random.seed(123)
m = 4000

churn_data = pd.DataFrame({
    "账户余额": np.random.lognormal(mean=10, sigma=1.5, size=m),
    "月交易次数": np.random.poisson(lam=12, size=m),
    "月交易金额": np.random.lognormal(mean=9, sigma=1.2, size=m),
    "产品持有数": np.random.poisson(lam=2, size=m).clip(1, 8),
    "客户年限_月": np.random.exponential(scale=36, size=m).clip(1, 120).astype(int),
    "投诉次数": np.random.poisson(lam=0.3, size=m),
    "客服联系次数": np.random.poisson(lam=0.8, size=m),
    "登录频率_周均": np.random.poisson(lam=3, size=m),
    "最近交易距今_天": np.random.exponential(scale=10, size=m).clip(1, 90).astype(int),
})

# 构造流失标签——重点关注"行为信号"而不是"静态属性"
churn_logit = (-1.5
               - 0.3 * np.log(churn_data["账户余额"])          # 余额低 → 可能想清仓
               - 0.2 * churn_data["月交易次数"]                # 交易少 → 不活跃
               + 0.8 * churn_data["投诉次数"]                  # 投诉多 → 不满 ← 强信号！
               - 0.05 * churn_data["客户年限_月"]              # 老客户更忠诚
               - 0.3 * churn_data["登录频率_周均"]             # 不登录 → 即将流失 ← 强信号！
               + 0.06 * churn_data["最近交易距今_天"]          # 越久不交易越危险
               - 0.4 * churn_data["产品持有数"]                # 产品多 → 粘性高
               + np.random.normal(0, 0.6, m))
churn_data["流失"] = (churn_logit > np.percentile(churn_logit, 85)).astype(int)

print(f"👥 客户流失分析:")
print(f"   总客户数: {len(churn_data):,}")
print(f"   流失客户: {churn_data['流失'].sum():,} ({churn_data['流失'].mean()*100:.1f}%)")

# ---- 快速建模 ----
from sklearn.metrics import precision_recall_curve, average_precision_score

churn_X = churn_data.drop(columns=["流失"])
churn_y = churn_data["流失"]
churn_X_train, churn_X_test, churn_y_train, churn_y_test = train_test_split(
    churn_X, churn_y, test_size=0.25, random_state=42, stratify=churn_y
)

clf = GradientBoostingClassifier(n_estimators=150, max_depth=4, learning_rate=0.08, random_state=42)
clf.fit(churn_X_train, churn_y_train)
churn_prob = clf.predict_proba(churn_X_test)[:, 1]

# 找出最佳分类阈值（使 F1 最大化）
precision, recall, thresholds_pr = precision_recall_curve(churn_y_test, churn_prob)
f1_scores = 2 * precision * recall / (precision + recall + 1e-10)
best_threshold = thresholds_pr[np.argmax(f1_scores)]
print(f"\n🎯 最佳分类阈值: {best_threshold:.3f}")
pred_label = (churn_prob >= best_threshold).astype(int)
print(f"   精确率(Precision): {precision_score(churn_y_test, pred_label):.3f}")
print(f"   召回率(Recall):    {recall_score(churn_y_test, pred_label):.3f}")
print(f"   F1 分数:           {f1_score(churn_y_test, pred_label):.3f}")

# 高危客户画像
top_n = int(len(churn_prob) * 0.1)
top_indices = np.argsort(churn_prob)[-top_n:]
top_clients = churn_data.iloc[churn_X_test.index[top_indices]]
actual_churn_in_top = churn_y_test.iloc[top_indices].sum()
print(f"\n🔴 预测流失概率 Top 10% 客户画像:")
print(f"   平均账户余额:    ¥{top_clients['账户余额'].mean():,.0f}")
print(f"   平均月交易次数:   {top_clients['月交易次数'].mean():.1f}")
print(f"   平均登录频率/周:  {top_clients['登录频率_周均'].mean():.1f}")
print(f"   平均最近交易距今: {top_clients['最近交易距今_天'].mean():.0f} 天")
print(f"   其中真实流失:     {actual_churn_in_top}/{top_n} (命中率 {actual_churn_in_top/top_n*100:.1f}%)")
print(f"   → 如果重点挽留这 Top10% 客户，可挽回 {actual_churn_in_top/top_n*100:.0f}% 的潜在流失！")
```

---

## <a id="8"></a>第八阶段：深度学习

### 8.1 PyTorch 基础

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import Dataset, DataLoader
import numpy as np

# ---- Tensor 操作 ----
x = torch.tensor([1.0, 2.0, 3.0])           # CPU Tensor
y = torch.randn(3, 4)                        # 3x4 随机张量
a = torch.tensor([[1, 2], [3, 4]], dtype=torch.float32)
b = torch.tensor([[5, 6], [7, 8]], dtype=torch.float32)

print(a @ b)        # 矩阵乘法
print(a * b)        # 逐元素乘法

# GPU 加速
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
x = x.to(device)

# ---- 自定义数据集 ----
class TabularDataset(Dataset):
    def __init__(self, X, y):
        self.X = torch.tensor(X, dtype=torch.float32)
        self.y = torch.tensor(y, dtype=torch.long)

    def __len__(self):
        return len(self.X)

    def __getitem__(self, idx):
        return self.X[idx], self.y[idx]

train_dataset = TabularDataset(X_train, y_train)
train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)

# ---- 定义神经网络 ----
class MLP(nn.Module):
    """多层感知机"""
    def __init__(self, input_dim: int, hidden_dims: list[int], output_dim: int, dropout: float = 0.2):
        super().__init__()
        layers = []
        prev_dim = input_dim
        for hidden_dim in hidden_dims:
            layers.extend([
                nn.Linear(prev_dim, hidden_dim),
                nn.BatchNorm1d(hidden_dim),
                nn.ReLU(),
                nn.Dropout(dropout),
            ])
            prev_dim = hidden_dim
        layers.append(nn.Linear(prev_dim, output_dim))
        self.network = nn.Sequential(*layers)

    def forward(self, x):
        return self.network(x)

model = MLP(input_dim=X_train.shape[1], hidden_dims=[256, 128, 64], output_dim=10).to(device)

# ---- 训练循环 ----
criterion = nn.CrossEntropyLoss()
optimizer = optim.AdamW(model.parameters(), lr=0.001, weight_decay=1e-4)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=50)

def train_epoch(model, loader, optimizer, criterion, device):
    model.train()
    total_loss, correct, total = 0, 0, 0
    for X_batch, y_batch in loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)

        optimizer.zero_grad()
        outputs = model(X_batch)
        loss = criterion(outputs, y_batch)
        loss.backward()
        optimizer.step()

        total_loss += loss.item() * len(y_batch)
        correct += (outputs.argmax(dim=1) == y_batch).sum().item()
        total += len(y_batch)

    return total_loss / total, correct / total

@torch.no_grad()
def evaluate(model, loader, criterion, device):
    model.eval()
    total_loss, correct, total = 0, 0, 0
    for X_batch, y_batch in loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)
        outputs = model(X_batch)
        loss = criterion(outputs, y_batch)
        total_loss += loss.item() * len(y_batch)
        correct += (outputs.argmax(dim=1) == y_batch).sum().item()
        total += len(y_batch)
    return total_loss / total, correct / total

# 训练
epochs = 50
for epoch in range(epochs):
    train_loss, train_acc = train_epoch(model, train_loader, optimizer, criterion, device)
    val_loss, val_acc = evaluate(model, val_loader, criterion, device)
    scheduler.step()
    if (epoch + 1) % 10 == 0:
        lr = scheduler.get_last_lr()[0]
        print(f"Epoch {epoch+1:3d} | Train Loss: {train_loss:.4f} Acc: {train_acc:.4f} | Val Acc: {val_acc:.4f} | LR: {lr:.6f}")

# 保存模型
torch.save({
    'epoch': epoch,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'val_acc': val_acc,
}, "checkpoint.pt")
```

### 8.2 Transformers 库实战

```python
from transformers import (
    AutoTokenizer, AutoModelForSequenceClassification,
    Trainer, TrainingArguments, pipeline
)
from datasets import Dataset, load_dataset

# ---- 情感分析（开箱即用）----
classifier = pipeline("sentiment-analysis", model="uer/roberta-base-finetuned-chinanews-chinese")
print(classifier("这家餐厅的菜品非常美味！"))
# [{'label': 'positive', 'score': 0.9998}]

# ---- 微调预训练模型 ----
model_name = "bert-base-chinese"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)

def tokenize_function(examples):
    return tokenizer(
        examples["text"], truncation=True, padding="max_length", max_length=512
    )

dataset = Dataset.from_pandas(df[["text", "label"]])
dataset = dataset.map(tokenize_function, batched=True)

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    per_device_eval_batch_size=64,
    warmup_steps=500,
    weight_decay=0.01,
    logging_dir="./logs",
    logging_steps=100,
    evaluation_strategy="steps",
    eval_steps=500,
    save_steps=1000,
    load_best_model_at_end=True,
    metric_for_best_model="accuracy",
)

def compute_metrics(eval_pred):
    from sklearn.metrics import accuracy_score, f1_score
    logits, labels = eval_pred
    predictions = np.argmax(logits, axis=-1)
    return {"accuracy": accuracy_score(labels, predictions), "f1": f1_score(labels, predictions)}

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=dataset,
    eval_dataset=dataset.select(range(100)),  # 示例
    compute_metrics=compute_metrics,
)

trainer.train()
trainer.save_model("./fine-tuned-model")
```

### 8.3 深度学习核心概念

| 概念 | 一句话解释 | 在 PyTorch 中的体现 |
|------|-----------|---------------------|
| **反向传播** | 从输出向输入逐层计算梯度 | `loss.backward()` |
| **梯度下降** | 沿着梯度反方向更新参数 | `optimizer.step()` |
| **BatchNorm** | 归一化每层输入，加速训练 | `nn.BatchNorm1d/2d` |
| **Dropout** | 随机丢弃神经元，防过拟合 | `nn.Dropout(p=0.2)` |
| **学习率调度** | 训练过程中逐步降低学习率 | `CosineAnnealingLR`/`ReduceLROnPlateau` |
| **迁移学习** | 复用预训练模型的权重 | `from_pretrained()` |
| **Attention** | 让模型关注输入的不同部分 | Transformer 核心机制 |

### 🎯 第八阶段检验标准

- [ ] 能独立搭建 MLP/CNN 网络并完成训练
- [ ] 理解 loss.backward() → optimizer.step() 的原理
- [ ] 能用 HuggingFace Transformers 微调预训练模型
- [ ] 掌握过拟合诊断（train/val 曲线分析）

---

### 📝 经济方向例题 — 第八阶段

> 深度学习在金融领域最经典的应用莫过于**时间序列预测**。股票价格、汇率走势、GDP预测——这些时序数据天生适合用 LSTM 和 Transformer 来建模。下面这道例题带你用 LSTM 做股票收益率预测，是量化交易策略的基石。

**例题 8-1：LSTM 股票收益率预测**

```
💡 为什么这个任务重要？
   如果能比市场早一步预测股票涨跌方向，我们就可以构建超额收益策略。
   这个例子教你用 LSTM 处理金融时间序列，包括：
   - 滑动窗口构建（用过去30天的数据预测下一天的涨跌）
   - 收益率而不是价格作为目标（收益率更平稳）
   - 训练/验证集必须按时间顺序划分（不能随机打乱！这是金融时序的铁律）
   - 回测来验证策略的实际收益
```

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import Dataset, DataLoader
import numpy as np
import matplotlib.pyplot as plt

# ---- 生成模拟股票数据 ----
np.random.seed(42)
n_days = 1500  # 约6年的交易日

# 模拟具有波动聚集效应的收益率（GARCH-like）
returns = np.zeros(n_days)
volatility = np.ones(n_days) * 0.01
for t in range(1, n_days):
    # 波动率聚集：高波动后往往跟着高波动
    volatility[t] = np.sqrt(0.85 * volatility[t-1]**2 + 0.15 * returns[t-1]**2 + 0.00001)
    returns[t] = np.random.normal(0.0002, volatility[t])

prices = 100 * np.cumprod(1 + returns)

# 创建特征：用过去 30 天的收益率和技术指标来预测下一天的涨跌
lookback = 30

def create_sequences(returns, prices, lookback):
    """构造监督学习样本"""
    X, y = [], []
    for i in range(lookback, len(returns) - 1):
        # 特征：过去 lookback 天的收益率 + 5日/10日移动平均的收益率
        past_returns = returns[i - lookback:i]
        ma5 = np.mean(returns[i - 5:i])
        ma10 = np.mean(returns[i - 10:i])
        vol_30 = np.std(returns[i - 30:i])

        # 将它们拼接成特征向量
        features = np.concatenate([past_returns, [ma5, ma10, vol_30]])
        X.append(features)

        # 标签：下一天的涨跌（二分类）
        y.append(1 if returns[i + 1] > 0 else 0)

    return np.array(X), np.array(y)

X_all, y_all = create_sequences(returns, prices, lookback)
print(f"特征形状: {X_all.shape}  (样本数={X_all.shape[0]}, 特征维度={X_all.shape[1]})")
print(f"标签分布: 涨={y_all.sum():,} ({y_all.mean()*100:.1f}%), 跌={(1-y_all).sum():,}")

# ---- 按时间划分（不能随机打乱！这是金融数据的核心规则）----
split_idx = int(len(X_all) * 0.8)
X_train, X_test = X_all[:split_idx], X_all[split_idx:]
y_train, y_test = y_all[:split_idx], y_all[split_idx:]

print(f"\n训练集: {len(X_train):,} 样本 (前80%时间)")
print(f"测试集: {len(X_test):,} 样本 (后20%时间)")
print("⚠️ 注意：金融时序数据按时间划分，不能随机 shuffle！")

# ---- PyTorch Dataset ----
class StockDataset(Dataset):
    def __init__(self, X, y):
        # 输入reshape为 (batch, seq_len=lookback, features_per_step)
        # 这里我们把整个特征向量当做一个序列（lookback个时间步）
        self.X = torch.tensor(X, dtype=torch.float32).unsqueeze(-1)  # (N, features, 1)
        self.y = torch.tensor(y, dtype=torch.long)

    def __len__(self):
        return len(self.X)

    def __getitem__(self, idx):
        return self.X[idx], self.y[idx]

train_dataset = StockDataset(X_train, y_train)
test_dataset = StockDataset(X_test, y_test)
train_loader = DataLoader(train_dataset, batch_size=64, shuffle=True)  # 训练时可以shuffle
test_loader = DataLoader(test_dataset, batch_size=64, shuffle=False)

# ---- LSTM 模型 ----
class StockLSTM(nn.Module):
    def __init__(self, input_size=1, hidden_size=64, num_layers=2, dropout=0.2):
        super().__init__()
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers,
                            batch_first=True, dropout=dropout, bidirectional=True)
        self.fc = nn.Sequential(
            nn.Linear(hidden_size * 2, 32),  # *2 因为是双向
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(32, 2),  # 输出涨/跌概率
        )

    def forward(self, x):
        lstm_out, _ = self.lstm(x)
        last_output = lstm_out[:, -1, :]  # 取最后一个时间步
        return self.fc(last_output)

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = StockLSTM().to(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.AdamW(model.parameters(), lr=0.001, weight_decay=1e-4)
scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, mode='max', patience=10, factor=0.5)

# ---- 训练循环 ----
epochs = 50
train_losses, test_accs = [], []

for epoch in range(epochs):
    # 训练
    model.train()
    total_loss = 0
    for X_batch, y_batch in train_loader:
        X_batch, y_batch = X_batch.to(device), y_batch.to(device)
        optimizer.zero_grad()
        outputs = model(X_batch)
        loss = criterion(outputs, y_batch)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        optimizer.step()
        total_loss += loss.item()

    # 验证
    model.eval()
    correct, total = 0, 0
    with torch.no_grad():
        for X_batch, y_batch in test_loader:
            X_batch, y_batch = X_batch.to(device), y_batch.to(device)
            outputs = model(X_batch)
            correct += (outputs.argmax(dim=1) == y_batch).sum().item()
            total += len(y_batch)

    acc = correct / total
    train_losses.append(total_loss / len(train_loader))
    test_accs.append(acc)
    scheduler.step(acc)

    if (epoch + 1) % 10 == 0:
        print(f"Epoch {epoch+1:3d} | Loss: {total_loss/len(train_loader):.4f} | Test Acc: {acc:.4f} | LR: {scheduler.get_last_lr()[0]:.6f}")

print(f"\n📊 最终结果:")
print(f"   测试准确率: {test_accs[-1]:.4f}")
print(f"   随机猜测:   0.5000")
print(f"   提升:       {(test_accs[-1] - 0.5) * 100:.1f}%")
print(f"   (在金融领域，>52%已具有经济价值)")

# ---- 模拟交易回测 ----
model.eval()
all_probs = []
with torch.no_grad():
    for X_batch, _ in test_loader:
        outputs = model(X_batch.to(device))
        probs = torch.softmax(outputs, dim=1)[:, 1]  # 涨的概率
        all_probs.extend(probs.cpu().numpy())

# 简单策略：预测涨的概率 > 0.5 → 买入持有一天
test_returns = returns[split_idx + lookback:split_idx + lookback + len(all_probs)]
strategy_returns = []
for ret, prob in zip(test_returns, all_probs):
    if prob > 0.5:
        strategy_returns.append(ret)       # 持有一天
    else:
        strategy_returns.append(0)          # 空仓

market_cum = np.cumprod(1 + np.array(test_returns))
strategy_cum = np.cumprod(1 + np.array(strategy_returns))

print(f"\n💹 回测结果:")
print(f"   买入持有策略累计收益: {(market_cum[-1] - 1) * 100:.2f}%")
print(f"   LSTM策略累计收益:     {(strategy_cum[-1] - 1) * 100:.2f}%")
print(f"   超额收益:             {(strategy_cum[-1] - market_cum[-1]) * 100:.2f}%")

# 可视化
plt.figure(figsize=(12, 5))
plt.plot(market_cum, label="买入持有 (Buy & Hold)", color='gray', alpha=0.7)
plt.plot(strategy_cum, label="LSTM策略", color='#e63946')
plt.xlabel("交易日")
plt.ylabel("累计净值")
plt.title("LSTM 股票择时策略回测")
plt.legend()
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("lstm_strategy_backtest.png", dpi=150)
print("图表已保存至 lstm_strategy_backtest.png")
```

**例题 8-2：用 Transformer 做宏观经济预测**

```
💡 场景：
   预测下个季度的 GDP 增速，基于过去 20 个季度的宏观数据序列。
   Transformer 的自注意力机制天然适合捕捉序列中远距离的依赖关系——
   比如去年同期的数据对当前季度的季节性影响。
```

```python
"""
使用 Transformer Encoder 做宏观经济时间序列预测。
与 LSTM 不同，Transformer 可以并行处理整个序列，
并且通过 self-attention 捕捉任意距离的依赖。
"""
import torch.nn as nn

class MacroTransformer(nn.Module):
    """
    经济指标预测 Transformer
    输入: (batch, seq_len=20个季度, features=8个宏观指标)
    输出: (batch, 1) 下季度GDP增速
    """
    def __init__(self, input_dim=8, d_model=64, nhead=4, num_layers=3, dropout=0.1):
        super().__init__()
        self.input_proj = nn.Linear(input_dim, d_model)
        self.pos_encoding = nn.Parameter(torch.randn(1, 50, d_model) * 0.02)

        encoder_layer = nn.TransformerEncoderLayer(
            d_model=d_model, nhead=nhead, dim_feedforward=256,
            dropout=dropout, batch_first=True
        )
        self.transformer = nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
        self.regressor = nn.Sequential(
            nn.Linear(d_model, 32),
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(32, 1),
        )

    def forward(self, x):
        # x: (batch, seq_len, input_dim)
        x = self.input_proj(x)                       # (B, S, d_model)
        x = x + self.pos_encoding[:, :x.shape[1], :]  # 加位置编码
        x = self.transformer(x)                       # (B, S, d_model)
        x = x.mean(dim=1)                             # 全局池化
        return self.regressor(x)

# 模拟宏观数据
np.random.seed(123)
n_quarters = 80  # 20年数据
features = ["GDP增速", "CPI", "PMI", "M2增速", "社融增速", "失业率", "出口增速", "房地产投资增速"]

macro_data = np.zeros((n_quarters, len(features)))
for i, name in enumerate(features):
    # 用 AR(1) 过程模拟每个宏观指标
    vals = [np.random.normal(0, 0.5)]
    for t in range(1, n_quarters):
        vals.append(0.7 * vals[-1] + np.random.normal(0, 0.3))
    macro_data[:, i] = np.array(vals) + np.random.choice([-2, 0, 2])  # 加不同均值

print(f"宏观数据: {n_quarters}个季度 × {len(features)}个指标")
print(f"指标列表: {', '.join(features)}")
print(f"\n模型可直接用于真实数据（从 Wind/彭博等终端导出）")
```

---

## <a id="9"></a>第九阶段：计算机视觉（CV）

### 9.1 OpenCV 基础

```python
import cv2
import numpy as np

# ---- 图像读取与处理 ----
img = cv2.imread("photo.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)         # 灰度化
blurred = cv2.GaussianBlur(gray, (5, 5), 0)           # 高斯模糊
edges = cv2.Canny(blurred, 50, 150)                    # 边缘检测

# ---- 图像变换 ----
resized = cv2.resize(img, (224, 224))                  # 缩放
rotated = cv2.rotate(img, cv2.ROTATE_90_CLOCKWISE)     # 旋转
flipped = cv2.flip(img, 1)                             # 水平翻转

# ---- 人脸检测（Haar Cascade）----
face_cascade = cv2.CascadeClassifier(cv2.data.haarcascades + 'haarcascade_frontalface_default.xml')
faces = face_cascade.detectMultiScale(gray, scaleFactor=1.1, minNeighbors=5, minSize=(30, 30))

for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 2)

cv2.imwrite("output.jpg", img)

# ---- 视频处理 ----
cap = cv2.VideoCapture(0)  # 打开摄像头

while True:
    ret, frame = cap.read()
    if not ret:
        break
    cv2.imshow("Camera", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### 9.2 PyTorch 图像分类（CNN）

```python
import torch
import torch.nn as nn
import torchvision.transforms as transforms
from torchvision.datasets import ImageFolder
from torch.utils.data import DataLoader

# ---- 图像预处理 ----
train_transform = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.RandomHorizontalFlip(p=0.5),
    transforms.RandomRotation(15),
    transforms.ColorJitter(brightness=0.2, contrast=0.2, saturation=0.2),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

val_transform = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

# ---- 自定义 CNN ----
class SimpleCNN(nn.Module):
    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.features = nn.Sequential(
            # Block 1
            nn.Conv2d(3, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32), nn.ReLU(inplace=True),
            nn.Conv2d(32, 32, kernel_size=3, padding=1),
            nn.BatchNorm2d(32), nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            # Block 2
            nn.Conv2d(32, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64), nn.ReLU(inplace=True),
            nn.Conv2d(64, 64, kernel_size=3, padding=1),
            nn.BatchNorm2d(64), nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),

            # Block 3
            nn.Conv2d(64, 128, kernel_size=3, padding=1),
            nn.BatchNorm2d(128), nn.ReLU(inplace=True),
            nn.MaxPool2d(2, 2),
        )
        self.classifier = nn.Sequential(
            nn.AdaptiveAvgPool2d((1, 1)),
            nn.Flatten(),
            nn.Linear(128, 256),
            nn.ReLU(inplace=True),
            nn.Dropout(0.5),
            nn.Linear(256, num_classes),
        )

    def forward(self, x):
        x = self.features(x)
        x = self.classifier(x)
        return x

# ---- 迁移学习（推荐：使用预训练模型）----
from torchvision.models import resnet50, ResNet50_Weights

model = resnet50(weights=ResNet50_Weights.IMAGENET1K_V2)

# 冻结前面层
for param in model.parameters():
    param.requires_grad = False

# 替换分类头
num_features = model.fc.in_features
model.fc = nn.Sequential(
    nn.Linear(num_features, 256),
    nn.ReLU(),
    nn.Dropout(0.3),
    nn.Linear(256, 10),
)

# 只训练分类头（或使用更小的 lr 微调全部层）
optimizer = torch.optim.AdamW(model.fc.parameters(), lr=0.001)
```

### 9.3 目标检测（YOLO）

```python
from ultralytics import YOLO

# ---- 训练 ----
model = YOLO("yolo11n.pt")  # 加载预训练模型 (nano版本)
results = model.train(
    data="dataset.yaml",       # 数据集配置文件
    epochs=100,
    imgsz=640,
    batch=16,
    lr0=0.001,
    device="cuda",
    patience=10,               # 早停
)

# ---- 推理 ----
model = YOLO("runs/detect/train/weights/best.pt")
results = model("image.jpg", conf=0.5)
for r in results:
    boxes = r.boxes   # 边界框
    for box in boxes:
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        conf = box.conf[0].item()
        cls_id = int(box.cls[0].item())
        print(f"类别: {model.names[cls_id]}, 置信度: {conf:.2f}, 坐标: ({x1:.0f}, {y1:.0f}, {x2:.0f}, {y2:.0f})")
    r.save("result.jpg")

# ---- 实时视频检测 ----
results = model(source=0, show=True)  # 摄像头实时检测

# ---- 导出为 ONNX（部署用）----
model.export(format="onnx")
```

### 🎯 第九阶段检验标准

- [ ] 掌握 OpenCV 基本图像操作
- [ ] 能构建 CNN 并完成图像分类训练
- [ ] 理解迁移学习（冻结/微调）的策略
- [ ] 能使用 YOLO 完成目标检测任务

---

### 📝 经济方向例题 — 第九阶段

> 计算机视觉在金融经济领域的应用比你想象的更广泛——从**票据OCR识别**到**卫星图像分析经济活动**，CV技术正在深入改变金融行业。这两道题带你从入门到实战。

**例题 9-1：发票/收据 OCR 识别（经济票据数字化）**

```
💡 场景：财务部门每天收到数百张发票，手工录入耗时且易出错。
   OCR + 关键信息提取可以自动识别发票上的：
  - 发票号码、开票日期
  - 卖方/买方名称
  - 金额、税额、合计
  - 商品明细

  本节演示如何用 EasyOCR + PaddleOCR 完成票据识别。
```

```python
"""
发票 OCR 识别流水线：预处理 → OCR → 关键信息提取
注意：实际项目需要先安装 easyocr: pip install easyocr
"""
import cv2
import numpy as np
import re

# ---- 图像预处理（提高 OCR 准确率的关键！）----
def preprocess_invoice(image_path: str) -> np.ndarray:
    """对发票图像做预处理，提升OCR识别率"""
    img = cv2.imread(image_path)
    if img is None:
        raise FileNotFoundError(f"无法读取图片: {image_path}")

    # 1. 转灰度
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

    # 2. 自适应二值化（处理光照不均）
    binary = cv2.adaptiveThreshold(
        gray, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
        cv2.THRESH_BINARY, 11, 2
    )

    # 3. 去噪
    denoised = cv2.fastNlMeansDenoising(binary, h=10)

    # 4. 倾斜校正（透视变换）
    coords = cv2.findNonZero(denoised)
    if coords is not None:
        rect = cv2.minAreaRect(coords)
        angle = rect[-1]
        if abs(angle) > 0.5:
            h, w = denoised.shape
            center = (w // 2, h // 2)
            M = cv2.getRotationMatrix2D(center, angle, 1.0)
            denoised = cv2.warpAffine(denoised, M, (w, h),
                                       borderMode=cv2.BORDER_REPLICATE)

    return denoised

# ---- OCR 识别 ----
def extract_invoice_info(image: np.ndarray) -> dict:
    """
    在真实项目中使用 EasyOCR：
    import easyocr
    reader = easyocr.Reader(['ch_sim', 'en'])
    results = reader.readtext(image)
    texts = [r[1] for r in results]
    """
    # 模拟OCR结果（实际替换为 easyocr.readtext）
    texts = [
        "增值税普通发票", "发票号码: 4401234567",
        "开票日期: 2025年06月15日",
        "卖方: 深圳科技有限公司", "纳税人识别号: 91440300XXXXXXXXXX",
        "买方: 上海贸易有限公司",
        "金额: ¥48,500.00", "税额: ¥6,305.00", "价税合计: ¥54,805.00",
    ]

    info = {}
    for text in texts:
        # 正则抽取关键字段
        if "发票号码" in text:
            m = re.search(r'(\d{10,})', text)
            if m: info["发票号码"] = m.group(1)
        elif "开票日期" in text:
            info["开票日期"] = text.split(":")[-1].strip()
        elif "卖方" in text:
            info["卖方"] = text.split(":")[-1].strip()
        elif "买方" in text:
            info["买方"] = text.split(":")[-1].strip()
        elif "金额" in text:
            m = re.search(r'¥?([\d,]+\.?\d*)', text)
            if m: info["金额"] = float(m.group(1).replace(",", ""))
        elif "税额" in text:
            m = re.search(r'¥?([\d,]+\.?\d*)', text)
            if m: info["税额"] = float(m.group(1).replace(",", ""))
        elif "价税合计" in text:
            m = re.search(r'¥?([\d,]+\.?\d*)', text)
            if m: info["价税合计"] = float(m.group(1).replace(",", ""))

    return info

# 使用示例
print("📄 发票OCR识别结果（模拟）:")
info = extract_invoice_info(None)
for k, v in info.items():
    if isinstance(v, float):
        print(f"   {k}: ¥{v:,.2f}")
    else:
        print(f"   {k}: {v}")
```

**例题 9-2：卫星图像分析区域经济活动**

```
💡 场景：对冲基金和对冲基金用卫星图像监测工厂开工率、
   港口集装箱数量、商场停车场饱和度……这些"另类数据"
   提供了传统经济指标之外的信息优势。

   近期真实案例：通过卫星图像监测特斯拉工厂的停车场和
   物流区域，可以提前预估季度交付量。

思路：
1. 用 YOLO 检测停车场中的车辆数量 → 反映商场/工厂活跃度
2. 用语义分割计算集装箱占用率 → 反映贸易活跃度
3. 对比不同时期图像 → 量化经济活动变化
```

```python
"""
卫星图像经济活动分析 — 概念验证框架
实际应用需配合高分辨率卫星图像（如 Planet、Maxar）
"""
from ultralytics import YOLO
import cv2, numpy as np

def analyze_economic_activity(satellite_image_path: str) -> dict:
    """
    分析卫星图像中的经济活动指标
    真实项目需使用微调过的 YOLO 模型（检测车、船、集装箱等）
    """
    # 加载预训练模型
    model = YOLO("yolo11n.pt")

    img = cv2.imread(satellite_image_path)
    results = model(img, conf=0.25)[0]

    # 统计各类目数量
    counts = {}
    for box in results.boxes:
        cls_name = model.names[int(box.cls[0])]
        counts[cls_name] = counts.get(cls_name, 0) + 1

    # 经济活动评分
    car_score = min(counts.get("car", 0) / 50, 1.0) * 0.3
    truck_score = min(counts.get("truck", 0) / 20, 1.0) * 0.5
    ship_score = min(counts.get("boat", 0) / 5, 1.0) * 0.2

    activity_index = car_score + truck_score + ship_score

    return {
        "检测到物体": counts,
        "车辆数": counts.get("car", 0) + counts.get("truck", 0),
        "经济活动指数": round(activity_index, 2),
        "评级": "高活跃" if activity_index > 0.6 else ("中等" if activity_index > 0.3 else "低活跃"),
    }

# 示例
# result = analyze_economic_activity("port_satellite.jpg")
# print(f"经济活动指数: {result['经济活动指数']} — {result['评级']}")
```

---

## <a id="10"></a>第十阶段：自然语言处理（NLP）与大模型（LLM）

### 10.1 LangChain — LLM 应用开发框架

```python
"""
LangChain 是构建 LLM 应用的核心框架。
注意：2026年 LangChain 生态已发生较大变化，以下为最佳实践。
"""
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_core.messages import HumanMessage, AIMessage

# ---- 基础 LLM 调用 ----
llm = ChatOpenAI(model="gpt-4o", temperature=0.7)
response = llm.invoke("用一句话解释什么是机器学习")
print(response.content)

# ---- 提示词模板 ----
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}，擅长{skill}。请用中文回答。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{question}"),
])

chain = prompt | llm | StrOutputParser()

result = chain.invoke({
    "role": "Python编程导师",
    "skill": "用通俗易懂的方式讲解编程概念",
    "history": [
        HumanMessage(content="我想学Python"),
        AIMessage(content="很好！让我们从基础开始。你想先了解哪部分？"),
    ],
    "question": "什么是装饰器？",
})
print(result)

# ---- RAG（检索增强生成）----
from langchain_community.document_loaders import PyPDFLoader, TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# 1. 加载文档
loader = PyPDFLoader("knowledge_base.pdf")
documents = loader.load()

# 2. 文本分割
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200, separators=["\n\n", "\n", "。", ".", " "]
)
chunks = text_splitter.split_documents(documents)

# 3. 向量化存储
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")

# 4. 创建 RAG 链
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

from langchain_core.runnables import RunnablePassthrough

def format_docs(docs):
    return "\n\n".join(doc.page_content for doc in docs)

rag_prompt = ChatPromptTemplate.from_messages([
    ("system", "根据以下参考资料回答问题。如果无法从资料中找到答案，请明确说明。\n\n参考资料:\n{context}"),
    ("human", "{question}"),
])

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("什么是Python的GIL？")
print(answer)
```

### 10.2 Function Calling / Tool Use

```python
"""
让 LLM 调用外部工具 —— AI Agent 的核心能力
"""
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from typing import Literal
import json

# ---- 定义工具 ----
@tool
def search_weather(city: str) -> str:
    """查询指定城市的天气信息"""
    # 实际项目中调用天气 API
    weather_data = {"北京": "晴，25°C", "上海": "多云，28°C", "深圳": "阵雨，30°C"}
    return weather_data.get(city, f"未找到{city}的天气信息")

@tool
def calculate(expression: str) -> str:
    """执行数学计算。expression 为数学表达式字符串，如 '2 + 3 * 4'"""
    try:
        result = eval(expression)  # 生产环境需用安全的表达式求值器
        return f"计算结果: {result}"
    except Exception as e:
        return f"计算出错: {e}"

@tool
def search_database(query: str) -> str:
    """在知识库中搜索信息"""
    # 模拟数据库查询
    kb = {"Python": "一种高级编程语言", "GIL": "全局解释器锁", "装饰器": "修改函数行为的语法糖"}
    for key, value in kb.items():
        if key in query:
            return f"找到: {key} — {value}"
    return "未找到相关信息"

# ---- 创建 Agent ----
llm = ChatOpenAI(model="gpt-4o", temperature=0)
tools = [search_weather, calculate, search_database]

agent_executor = create_react_agent(llm, tools)

# 运行 Agent
result = agent_executor.invoke({
    "messages": [("user", "北京今天天气怎么样？另外请帮我计算 (15 + 8) * 3")]
})
print(result["messages"][-1].content)
```

### 10.3 Vector Database（向量数据库）

```python
"""
向量数据库是 RAG 和语义搜索的核心基础设施
"""

# ---- Milvus（生产环境首选）----
from pymilvus import connections, Collection, FieldSchema, CollectionSchema, DataType

connections.connect(host="localhost", port="19530")

# 定义 Schema
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=65535),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=1536),
]
schema = CollectionSchema(fields, description="知识库向量存储")

collection = Collection(name="knowledge_base", schema=schema)

# 创建索引
index_params = {
    "metric_type": "COSINE",   # 余弦相似度
    "index_type": "IVF_FLAT",
    "params": {"nlist": 1024},
}
collection.create_index(field_name="embedding", index_params=index_params)

# 插入数据
texts = ["Python是门好语言", "机器学习很有趣", "深度学习是AI的核心"]
embeddings = openai_embed(texts)  # 获取 embedding

collection.insert([texts, embeddings])
collection.flush()

# 搜索
collection.load()
query_embedding = openai_embed(["如何学习AI"])[0]
results = collection.search(
    data=[query_embedding],
    anns_field="embedding",
    param={"metric_type": "COSINE", "params": {"nprobe": 10}},
    limit=5,
    output_fields=["text"],
)
for hits in results:
    for hit in hits:
        print(f"相似度: {hit.score:.4f}, 文本: {hit.entity.get('text')}")
```

### 10.4 Fine-tuning（微调）大模型

```python
"""
使用 LoRA 高效微调开源大模型（以 Qwen 为例）
"""
from transformers import (
    AutoModelForCausalLM, AutoTokenizer,
    TrainingArguments, Trainer, DataCollatorForSeq2Seq
)
from peft import LoraConfig, get_peft_model, TaskType
from datasets import Dataset

model_name = "Qwen/Qwen2.5-7B-Instruct"

# ---- 加载模型 ----
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# ---- LoRA 配置 ----
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=8,                          # LoRA 秩
    lora_alpha=32,
    lora_dropout=0.1,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj"],  # 目标模块
)
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()  # 通常只有原始参数的 0.1%~1%

# ---- 准备数据 ----
def format_instruction(example):
    return {
        "text": f"<|im_start|>system\n{example['system']}<|im_end|>\n"
                f"<|im_start|>user\n{example['instruction']}<|im_end|>\n"
                f"<|im_start|>assistant\n{example['output']}<|im_end|>"
    }

def tokenize(examples):
    return tokenizer(examples["text"], truncation=True, max_length=2048)

dataset = Dataset.from_json("training_data.jsonl")
dataset = dataset.map(format_instruction).map(tokenize, batched=True)

# ---- 训练 ----
training_args = TrainingArguments(
    output_dir="./qwen-lora-finetuned",
    num_train_epochs=3,
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    warmup_ratio=0.03,
    logging_steps=10,
    save_strategy="epoch",
    bf16=True,
    gradient_checkpointing=True,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=dataset,
    data_collator=DataCollatorForSeq2Seq(tokenizer=tokenizer, padding=True),
)

trainer.train()

# 保存 LoRA 权重（很小，通常只有几MB到几十MB）
model.save_pretrained("./lora-weights")
tokenizer.save_pretrained("./lora-weights")
```

### 🎯 第十阶段检验标准

- [ ] 能使用 LangChain 构建 RAG 应用
- [ ] 理解 Function Calling / Tool Use 并创建 Agent
- [ ] 掌握向量数据库的基本用法
- [ ] 能使用 LoRA 对开源模型进行指令微调

---

### 📝 经济方向例题 — 第十阶段

> NLP 和大模型在金融领域正在发生一场革命——从智能投顾到财报分析，从舆情监控到合规审查，大模型正成为每个金融机构的标配。下面是三个从易到难的金融 NLP 实战例题。

**例题 10-1：财经新闻情感分析（市场情绪指标）**

```
💡 场景：每日从财经新闻中提取市场情绪，构建"情绪指数"。
   研究显示，新闻情绪与短期市场走势存在显著相关性。
   
   从简单到高级，我们展示两种方案：
   方案A：用预训练情感分析模型直接判断
   方案B：构建 RAG 系统，让 LLM 综合多篇新闻给出投资建议
```

```python
from transformers import pipeline

# 方案A：预训练模型快速上手
sentiment_analyzer = pipeline(
    "sentiment-analysis",
    model="uer/roberta-base-finetuned-jd-binary-chinese"
)

financial_news = [
    "央行宣布降准0.5个百分点，释放长期资金约1万亿元，市场信心大振。",
    "A股三大指数集体收跌，两市超4000只个股下跌，成交额萎缩至6000亿。",
    "美联储维持利率不变，暗示年内可能降息两次，全球风险资产应声上涨。",
    "某房地产巨头公告称无法按时披露年报，引发市场对其流动性的担忧。",
    "新能源车销量再创新高，产业链上下游企业业绩普遍超预期。",
]

print("📰 财经新闻情感分析:\n")
for news in financial_news:
    result = sentiment_analyzer(news[:512])[0]  # 截断超长文本
    label = result['label']
    score = result['score']
    emoji = "🟢" if label == "positive" else ("🔴" if label == "negative" else "⚪")
    print(f"{emoji} [{label:8s} | 置信度: {score:.3f}] {news[:60]}...")

# 汇总情绪指数
scores = []
for news in financial_news:
    r = sentiment_analyzer(news[:512])[0]
    # 正=+1, 负=-1, 按置信度加权
    s = r['score'] if r['label'] == 'positive' else -r['score']
    scores.append(s)

sentiment_index = sum(scores) / len(scores)
print(f"\n📊 市场情绪指数: {sentiment_index:+.3f}  (范围: -1=极度悲观 ~ +1=极度乐观)")
if sentiment_index > 0.3:
    print("   → 市场情绪偏乐观，短期看多")
elif sentiment_index < -0.3:
    print("   → 市场情绪偏悲观，短期谨慎")
else:
    print("   → 市场情绪中性，方向不明")
```

**例题 10-2：金融 RAG 智能投顾（检索增强生成）**

```
💡 场景：构建一个基于公司财报、研报的智能问答系统。
   投资者问："茅台去年营收多少？增长了多少？"
   系统从知识库中检索茅台最新年报，结合 LLM 给出精准回答。
   
   这个架构比让 LLM"裸答"靠谱得多——因为：
   · LLM 的训练数据可能滞后半年以上
   · 金融数据要求100%准确，不能靠"猜"
   · RAG 让答案可溯源——"这个数字来自2025年报第42页"
```

```python
"""
金融 RAG 智能投顾 — 从财报知识库到精准回答
"""
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_text_splitters import RecursiveCharacterTextSplitter

# ---- 模拟财报文档（实际项目从 PDF/网页加载）----
financial_docs = [
    """茅台集团2025年度报告摘要：
    营业总收入: 1,735亿元，同比增长16.8%
    归属于母公司净利润: 862亿元，同比增长15.3%
    基本每股收益: 68.64元
    加权平均净资产收益率: 30.2%
    拟每10股派发现金红利259.11元（含税），分红比例51.9%
    """,
    """宁德时代2025年度报告摘要：
    营业总收入: 4,892亿元，同比增长22.1%
    归属于母公司净利润: 528亿元，同比增长28.7%
    动力电池全球市占率: 37.9%，连续8年全球第一
    研发投入: 248亿元，占营收5.1%
    """,
    """宏观经济数据2025Q4：
    GDP同比增速: 5.2%
    CPI同比: 0.3%
    制造业PMI: 50.3
    M2同比增速: 8.7%
    1年期LPR: 3.10%, 5年期以上LPR: 3.60%
    """,
    """比亚迪2025年度报告摘要：
    营业总收入: 7,820亿元，同比增长27.5%
    归属于母公司净利润: 385亿元，同比增长33.2%
    新能源汽车销量: 427万辆，全球第一
    海外市场营收占比: 28%，同比提升6个百分点
    """,
]

# ---- 文档分割与向量化 ----
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = text_splitter.create_documents(financial_docs)

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./finance_kb")
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# ---- RAG 链 ----
llm = ChatOpenAI(model="gpt-4o", temperature=0.2)

system_prompt = """你是一个专业的金融分析师。请严格基于以下参考资料回答用户问题。
规则：
1. 每个数字必须能在参考资料中找到出处
2. 如果资料中没有相关信息，明确说"参考资料中未包含此信息"
3. 引用时标注数据来源（如"根据茅台2025年报"）
4. 回答简洁专业，用中文

参考资料:
{context}"""

rag_prompt = ChatPromptTemplate.from_messages([
    ("system", system_prompt),
    ("human", "{question}"),
])

rag_chain = (
    {"context": retriever | (lambda docs: "\n\n---\n\n".join(d.page_content for d in docs)),
     "question": lambda x: x}
    | rag_prompt | llm | StrOutputParser()
)

# 测试提问
questions = [
    "茅台2025年营收和净利润分别是多少？",
    "比亚迪和宁德时代哪家公司增长更快？",
    "目前5年期LPR利率是多少？",
]

print("🤖 金融智能投顾问答:\n")
for q in questions:
    answer = rag_chain.invoke(q)
    print(f"Q: {q}")
    print(f"A: {answer[:200]}...")
    print()
```

**例题 10-3：金融舆情监控 Agent（多工具协作）**

```
💡 场景：构建一个金融情报 Agent，能够自动：
   1. 搜索特定公司的最新新闻
   2. 分析新闻中的情感倾向
   3. 查询该公司最新股价
   4. 综合三者给出一段投资简报

   这就是 Agent 的核心价值——不是单一模型，而是"模型+工具"的组合。
```

```python
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from langchain_openai import ChatOpenAI
import random

# 定义金融专用工具
@tool
def search_financial_news(company: str, days: int = 7) -> str:
    """搜索指定公司最近N天的财经新闻"""
    # 实际项目调用新闻API（如 NewsAPI、Bloomberg）
    news_templates = [
        f"{company}发布最新财报，业绩{'超' if random.random()>0.4 else '不及'}预期",
        f"分析师{'上调' if random.random()>0.5 else '下调'}{company}目标价至{random.randint(50,500)}元",
        f"{company}宣布{random.choice(['新产品发布','战略合作','股份回购','组织架构调整'])}",
    ]
    return "\n".join(random.sample(news_templates, min(2, len(news_templates))))

@tool
def get_stock_price(ticker: str) -> str:
    """查询股票实时价格和涨跌幅"""
    price = round(random.uniform(50, 800), 2)
    change_pct = round(random.uniform(-5, 5), 2)
    return f"{ticker}: ¥{price} ({change_pct:+.2f}%)"

@tool
def analyze_market_sentiment(news_text: str) -> str:
    """分析新闻文本的市场情绪"""
    # 简化版——实际可用 LLM 或专用模型
    positive_words = ["上涨", "增长", "利好", "超预期", "突破", "创新高"]
    negative_words = ["下跌", "下滑", "不及预期", "风险", "亏损", "危机"]
    pos = sum(w in news_text for w in positive_words)
    neg = sum(w in news_text for w in negative_words)
    if pos > neg:
        return f"正面情绪 (正面词{pos}个 > 负面词{neg}个) → 短期偏多"
    elif neg > pos:
        return f"负面情绪 (负面词{neg}个 > 正面词{pos}个) → 短期偏空"
    else:
        return "中性情绪 → 方向不明"

# 创建金融情报 Agent
llm = ChatOpenAI(model="gpt-4o", temperature=0.2)
tools = [search_financial_news, get_stock_price, analyze_market_sentiment]

agent = create_react_agent(llm, tools)

print("🕵️ 金融舆情 Agent 运行示例:\n")
result = agent.invoke({
    "messages": [("user", "请分析茅台(600519)的最新情况，包括新闻、股价、市场情绪，并给出简短投资建议。")]
})
# 取Agent的最终回复（不是中间思考过程）
final_msg = result["messages"][-1]
print(final_msg.content[:500] if hasattr(final_msg, 'content') else str(final_msg)[:500])
```

---

## <a id="11"></a>第十一阶段：AI 全栈项目实战

### 项目1：AI 智能客服系统

```
技术栈：FastAPI + React + LangChain + Chroma + PostgreSQL

功能：
- 文档上传 → 自动向量化 → RAG 问答
- 多轮对话记忆
- 不满意时转人工
- 对话记录存储与分析
```

```python
# backend/services/chat_service.py — 核心逻辑
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from sqlalchemy.orm import Session
from models.chat_history import ChatHistory

class CustomerServiceAI:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4o", temperature=0.5)
        self.embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
        self.vectorstore = Chroma(
            persist_directory="./chroma_kb",
            embedding_function=self.embeddings,
        )
        self.retriever = self.vectorstore.as_retriever(search_kwargs={"k": 4})

    def _build_prompt(self) -> ChatPromptTemplate:
        return ChatPromptTemplate.from_messages([
            ("system", """你是一个专业的客服助手。请：
1. 优先根据提供的知识库回答问题
2. 如果知识库没有答案，礼貌地告知并建议转人工
3. 保持友好、专业的态度
4. 回答简洁清晰

知识库参考:
{context}"""),
            ("human", "{question}"),
        ])

    async def chat(self, user_id: int, question: str, db: Session) -> dict:
        # 检索相关文档
        docs = self.retriever.invoke(question)
        context = "\n\n".join(doc.page_content for doc in docs)

        # 生成回答
        prompt = self._build_prompt()
        chain = prompt | self.llm | StrOutputParser()
        answer = chain.invoke({"context": context, "question": question})

        # 保存对话记录
        chat_record = ChatHistory(
            user_id=user_id,
            role="user",
            content=question,
        )
        db.add(chat_record)
        db.add(ChatHistory(
            user_id=user_id,
            role="assistant",
            content=answer,
        ))
        db.commit()

        return {
            "answer": answer,
            "sources": [doc.metadata.get("source", "未知") for doc in docs],
            "need_human": "转人工" in answer or "无法回答" in answer,
        }
```

### 项目2：AI 图像分析平台

```
技术栈：FastAPI + React + YOLO + OpenAI Vision API + Redis

功能：
- 图片上传 → 目标检测（YOLO）+ 场景描述（Vision API）
- 批量处理
- 结果可视化
- 历史记录
```

```python
# backend/services/vision_service.py
from ultralytics import YOLO
from openai import OpenAI
import cv2
import numpy as np
from PIL import Image
import io

class VisionService:
    def __init__(self):
        self.yolo_model = YOLO("yolo11x.pt")
        self.openai_client = OpenAI()

    async def analyze_image(self, image_bytes: bytes) -> dict:
        # 1. YOLO 目标检测
        nparr = np.frombuffer(image_bytes, np.uint8)
        img = cv2.imdecode(nparr, cv2.IMREAD_COLOR)

        yolo_results = self.yolo_model(img, conf=0.3)[0]
        detections = []
        for box in yolo_results.boxes:
            detections.append({
                "class": self.yolo_model.names[int(box.cls[0])],
                "confidence": float(box.conf[0]),
                "bbox": box.xyxy[0].tolist(),
            })

        # 2. Vision API 场景描述
        import base64
        img_b64 = base64.b64encode(image_bytes).decode("utf-8")
        response = self.openai_client.chat.completions.create(
            model="gpt-4o",
            messages=[{
                "role": "user",
                "content": [
                    {"type": "text", "text": "详细描述这张图片的内容，包括场景、物体、人物、色调等。用中文回答，不超过200字。"},
                    {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{img_b64}"}},
                ],
            }],
            max_tokens=500,
        )
        description = response.choices[0].message.content

        return {
            "detections": detections,
            "description": description,
            "total_objects": len(detections),
            "unique_classes": len(set(d["class"] for d in detections)),
        }
```

### 项目3：个人 AI 学习助手

```
技术栈：Next.js + FastAPI + RAG + Ollama（本地模型）+ SQLite

功能：
- 上传学习资料 → 自动分段、向量化
- 对话式问答
- 自动生成学习笔记和思维导图
- 学习进度追踪
```

### 🎯 第十一阶段检验标准

- [ ] 能独立完成一个 AI 全栈项目的架构设计
- [ ] 掌握前后端通信（RESTful API + Server-Sent Events 流式输出）
- [ ] 能整合模型推理、数据库、缓存到统一服务中

---

### 📝 经济方向例题 — 第十一阶段

> 全栈项目是整个学习旅途中最有成就感的环节——把你学到的所有技术整合成一个能真正运行的系统。下面两个项目分别代表了金融 AI 的两种主流形态：**智能分析工具**和**自动化交易系统**。

**项目4：AI 量化策略研究平台**

```
💡 这是一个面向量化研究员的 Web 平台，集成了：
   · 数据管理：从 Tushare/AkShare 拉取 A 股数据
   · 策略编写：用户在前端写 Python 策略，后端沙箱执行
   · 回测引擎：计算收益率、夏普比率、最大回撤
   · 结果可视化：收益曲线、回撤曲线、月度热力图

技术栈：Next.js + FastAPI + Redis + PostgreSQL + Docker

系统架构：
  前端(React) → REST API → FastAPI后端
                              ├── 回测服务 (celery异步任务)
                              ├── 数据服务 (AkShare + 缓存)
                              └── 结果存储 (PostgreSQL)
```

```python
"""
量化策略回测引擎 — FastAPI + Celery 异步回测
这是平台最核心的后端服务
"""
import numpy as np
import pandas as pd
from dataclasses import dataclass
from typing import Callable

@dataclass
class BacktestResult:
    """回测结果数据类"""
    total_return: float       # 总收益率
    annual_return: float      # 年化收益率
    annual_volatility: float  # 年化波动率
    sharpe_ratio: float       # 夏普比率
    max_drawdown: float       # 最大回撤
    win_rate: float           # 胜率
    total_trades: int         # 总交易次数
    daily_returns: list[float]  # 每日收益率序列（供前端画图）

def backtest_ma_cross(data: pd.DataFrame, short_window: int = 5,
                      long_window: int = 20, initial_capital: float = 1000000) -> BacktestResult:
    """
    经典双均线策略回测引擎
    data 必须包含列: date, open, high, low, close, volume
    """
    df = data.copy()
    df["ma_short"] = df["close"].rolling(short_window).mean()
    df["ma_long"] = df["close"].rolling(long_window).mean()

    # 信号：短均线 > 长均线 → 买入持仓，否则空仓
    df["signal"] = 0
    df.loc[df["ma_short"] > df["ma_long"], "signal"] = 1

    # 日收益率
    df["daily_ret"] = df["close"].pct_change()
    df["strategy_ret"] = df["daily_ret"] * df["signal"].shift(1)

    # 计算指标
    strategy_ret = df["strategy_ret"].dropna()
    n_days = len(strategy_ret)

    total_ret = (1 + strategy_ret).prod() - 1
    ann_ret = (1 + total_ret) ** (252 / n_days) - 1
    ann_vol = strategy_ret.std() * np.sqrt(252)
    sharpe = (ann_ret - 0.03) / ann_vol if ann_vol > 0 else 0

    # 最大回撤
    cum_ret = (1 + strategy_ret).cumprod()
    running_max = cum_ret.cummax()
    drawdown = (cum_ret / running_max - 1)
    max_dd = drawdown.min()

    # 交易统计
    trades = df["signal"].diff().abs().sum()
    win_rate = (strategy_ret > 0).mean()

    return BacktestResult(
        total_return=round(total_ret, 6),
        annual_return=round(ann_ret, 6),
        annual_volatility=round(ann_vol, 6),
        sharpe_ratio=round(sharpe, 4),
        max_drawdown=round(max_dd, 6),
        win_rate=round(win_rate, 4),
        total_trades=int(trades),
        daily_returns=[round(r, 6) for r in strategy_ret.tolist()],
    )

# FastAPI 路由（整合到项目中）
"""
@app.post("/api/backtest/ma-cross")
async def run_ma_backtest(
    ticker: str,
    short_window: int = 5,
    long_window: int = 20,
    start_date: str = "2024-01-01",
    end_date: str = "2025-12-31",
    initial_capital: float = 1000000,
):
    # 1. 从缓存/数据库获取历史数据
    data = await get_stock_data(ticker, start_date, end_date)
    
    # 2. 投递到 Celery 异步执行回测
    task = run_backtest_task.delay(data.to_dict(), short_window, long_window, initial_capital)
    
    return {"task_id": task.id, "status": "processing"}
"""
```

**项目5：AI 智能财经资讯平台（RAG + 多模态）**

```
💡 每日从多个信源聚合财经资讯，AI 自动：
   1. 去重聚合（同一事件多家报道合并为一条）
   2. 情感分析打分
   3. 关联相关上市公司
   4. 生成每日市场简报

技术栈：
   前端: Next.js (SSR + 实时推送)
   后端: FastAPI + LangChain + Milvus
   数据: PostgreSQL + Redis
   AI: GPT-4o + text-embedding-3 + 自训练分类模型
   
关键流程：
   爬虫 → NLP清洗 → 实体识别 → 情感分析 → 向量存储 → 前端展示
```

---

## <a id="12"></a>第十二阶段：部署与 MLOps

### 12.1 Docker 容器化

```dockerfile
# Dockerfile — AI 服务容器化
FROM python:3.12-slim

WORKDIR /app

# 安装系统依赖（OpenCV 需要）
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# 安装 Python 依赖
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制代码
COPY . .

# 暴露端口
EXPOSE 8000

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

# 启动（使用多 worker）
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

```yaml
# docker-compose.yml — 完整 AI 全栈部署
version: '3.8'

services:
  # 后端 API
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/aiapp
      - REDIS_URL=redis://redis:6379
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    volumes:
      - ./backend/uploads:/app/uploads
      - ./backend/chroma_db:/app/chroma_db
    restart: unless-stopped

  # 前端
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8000
    depends_on:
      - backend
    restart: unless-stopped

  # PostgreSQL
  db:
    image: pgvector/pgvector:pg16  # 支持向量搜索的 PostgreSQL
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=aiapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Redis（缓存 + Celery 消息队列）
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: unless-stopped

  # Celery Worker（异步任务）
  celery_worker:
    build: ./backend
    command: celery -A tasks worker --loglevel=info --concurrency=4
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/aiapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
      - db
    restart: unless-stopped

  # Nginx（反向代理 + 静态文件）
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - backend
      - frontend
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
```

### 12.2 CI/CD（GitHub Actions）

```yaml
# .github/workflows/deploy.yml
name: Deploy AI Full-Stack App

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        ports:
          - 5432:5432
        options: --health-cmd pg_isready --health-interval 10s --health-timeout 5s --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov

      - name: Run tests
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
        run: pytest --cov=backend --cov-report=xml

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          file: ./coverage.xml

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to server
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /app
            git pull origin main
            docker compose up -d --build
            docker system prune -f
```

### 12.3 模型服务化

```python
# ---- Triton Inference Server 配置（推荐用于生产）----
# config.pbtxt — 放在模型仓库目录中
"""
name: "image_classifier"
platform: "pytorch_libtorch"
input [
  { name: "input", data_type: TYPE_FP32, dims: [ -1, 3, 224, 224 ] }
]
output [
  { name: "output", data_type: TYPE_FP32, dims: [ -1, 1000 ] }
]
"""

# ---- BentoML（Pythonic 的模型部署）----
import bentoml
from pydantic import BaseModel

class AnalyzeRequest(BaseModel):
    text: str

@bentoml.service(resources={"gpu": 1})
class TextAnalyzer:
    def __init__(self):
        from transformers import pipeline
        self.classifier = pipeline("text-classification", model="my-finetuned-model")

    @bentoml.api
    def analyze(self, request: AnalyzeRequest) -> dict:
        result = self.classifier(request.text)[0]
        return {"label": result["label"], "score": result["score"]}

# 打包: bentoml build
# 部署: bentoml deploy
```

### 12.4 监控与可观测性

```python
"""
生产环境必备：日志、指标、追踪
"""
import logging
import time
from opentelemetry import trace
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from prometheus_fastapi_instrumentator import Instrumentator

# ---- 结构化日志 ----
logger = logging.getLogger("ai_service")
logger.setLevel(logging.INFO)

handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter(
    '{"time":"%(asctime)s","level":"%(levelname)s","module":"%(module)s","msg":"%(message)s"}'
))
logger.addHandler(handler)

# ---- FastAPI 集成监控 ----
app = FastAPI()

# Prometheus 指标
Instrumentator().instrument(app).expose(app)

# OpenTelemetry 追踪
FastAPIInstrumentor.instrument_app(app)

# ---- 自定义指标 ----
from prometheus_client import Counter, Histogram

inference_requests = Counter("ai_inference_total", "Total inference requests", ["model", "status"])
inference_latency = Histogram("ai_inference_latency_seconds", "Inference latency", ["model"])

@app.middleware("http")
async def monitor_requests(request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start

    logger.info(f"{request.method} {request.url.path} {response.status_code} {duration:.4f}s")
    return response
```

### 🎯 第十二阶段检验标准

- [ ] 能用 Docker 容器化自己的 AI 应用
- [ ] 掌握 docker-compose 编排多服务
- [ ] 了解 CI/CD 流水线的基本配置
- [ ] 知道如何对 AI 服务做监控

---

### 📝 经济方向例题 — 第十二阶段

**例题 12-1：金融 AI 模型的 Docker 部署**

```
💡 场景：你的信用评分模型训练好了，现在要部署到生产环境供银行实时调用。
   金融系统对部署有额外的严格要求：
   - 模型推理必须在 200ms 内完成（实时授信场景）
   - 必须支持 A/B 测试（新老模型灰度切换）
   - 推理日志必须完整保留（监管审计需要）
```

```dockerfile
# Dockerfile.prod — 信用评分模型生产部署
FROM python:3.12-slim

WORKDIR /app

# 安全加固（金融合规要求）
RUN groupadd -r scorer && useradd -r -g scorer scorer && \
    apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 curl && rm -rf /var/lib/apt/lists/*

# 安装依赖
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制模型文件（通常存放在对象存储，启动时下载）
COPY models/ /app/models/
COPY src/ /app/src/

# 安全检查
RUN chown -R scorer:scorer /app && chmod -R 750 /app/src

USER scorer
EXPOSE 8000

# 健康检查（确保模型已加载）
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
    CMD curl -sf http://localhost:8000/health || exit 1

CMD ["gunicorn", "-k", "uvicorn.workers.UvicornWorker", \
     "-w", "4", "--bind", "0.0.0.0:8000", \
     "--timeout", "30", "--access-logfile", "-", \
     "src.main:app"]
```

```python
# src/main.py — 金融模型服务（含A/B测试）
"""
生产环境的模型服务需要考虑：
1. 模型热加载（不重启服务更新模型）
2. A/B 测试分流
3. 推理延迟监控
4. 输入/输出日志（审计合规）
"""
import time, logging, hashlib
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
import joblib
import numpy as np

logger = logging.getLogger("credit_scorer")
app = FastAPI(title="信用评分服务")

# 模型注册表（支持多版本）
model_registry = {
    "v1": joblib.load("models/credit_score_v1.pkl"),
    "v2": joblib.load("models/credit_score_v2.pkl"),
}
active_model_key = "v1"  # 默认模型
ab_test_ratio = 0.1       # 10%流量使用 v2

class CreditRequest(BaseModel):
    user_id: str = Field(..., description="用户ID（脱敏）")
    income: float = Field(..., gt=0, description="月收入")
    debt_ratio: float = Field(..., ge=0, le=1.5, description="负债收入比")
    overdue_count_30d: int = Field(0, ge=0)
    overdue_count_60d: int = Field(0, ge=0)
    age: int = Field(..., ge=18, le=75)
    has_property: int = Field(0, ge=0, le=1)
    credit_utilization: float = Field(..., ge=0, le=1)

class CreditResponse(BaseModel):
    user_id: str
    score: int              # 信用分 (300-850)
    grade: str              # 信用等级
    probability_default: float  # 违约概率
    model_version: str      # 模型版本
    latency_ms: float

@app.post("/api/v1/credit/score", response_model=CreditResponse)
async def score_credit(request: CreditRequest):
    start = time.time()

    # A/B 测试分流（基于 user_id 哈希，保证同一用户始终用同一模型）
    hash_val = int(hashlib.md5(request.user_id.encode()).hexdigest(), 16) % 100
    model_key = "v2" if hash_val < ab_test_ratio * 100 else active_model_key

    model = model_registry[model_key]
    features = np.array([[
        request.income, request.debt_ratio,
        request.overdue_count_30d, request.overdue_count_60d,
        request.age, request.has_property, request.credit_utilization,
    ]])

    # 推理
    prob_default = float(model.predict_proba(features)[0, 1])
    # 概率转信用分 (300-850)
    score = int(850 - 550 * prob_default)

    # 评级
    if score >= 750: grade = "AAA"
    elif score >= 700: grade = "AA"
    elif score >= 650: grade = "A"
    elif score >= 600: grade = "BBB"
    elif score >= 500: grade = "BB"
    else: grade = "C"

    latency = (time.time() - start) * 1000

    # 审计日志
    logger.info(f"SCORE|user={request.user_id}|model={model_key}|"
                f"score={score}|grade={grade}|latency={latency:.1f}ms")

    return CreditResponse(
        user_id=request.user_id, score=score, grade=grade,
        probability_default=round(prob_default, 4),
        model_version=model_key, latency_ms=round(latency, 2),
    )

@app.get("/health")
async def health_check():
    return {"status": "healthy", "active_model": active_model_key,
            "models_loaded": list(model_registry.keys())}

@app.post("/api/v1/credit/switch-model")
async def switch_model(version: str, ratio: float = 0):
    """热切换模型版本（管理员接口）"""
    global active_model_key, ab_test_ratio
    if version not in model_registry:
        raise HTTPException(400, f"未知模型版本: {version}")
    active_model_key = version
    ab_test_ratio = ratio
    logger.warning(f"MODEL_SWITCH: {version}, AB_ratio={ratio}")
    return {"message": f"已切换到 {version}", "ab_ratio": ratio}
```

**例题 12-2：策略回测结果的 Grafana 监控大盘**

```
💡 生产环境中，量化策略的实时表现需要可视化监控。
   用 Prometheus 采集指标 + Grafana 展示，是行业标准做法。
   
关键监控指标：
- 策略实时收益率 vs 基准收益率
- 当前持仓 / 现金比例
- 今日信号 / 今日交易次数
- 模型推理延迟（防止滑点过大）
```

```python
# Prometheus 指标定义（集成到交易系统中）
from prometheus_client import Gauge, Counter, Histogram, start_http_server

# 策略表现指标
strategy_pnl = Gauge("strategy_total_pnl_yuan", "策略累计盈亏(元)")
strategy_position = Gauge("strategy_position_pct", "当前仓位比例")
strategy_daily_return = Gauge("strategy_daily_return_pct", "策略日收益率(%)")

# 基准对比
benchmark_return = Gauge("benchmark_daily_return_pct", "基准日收益率(%)")
excess_return = Gauge("strategy_excess_return_pct", "超额收益率(%)")

# 交易活跃度
trading_signals = Counter("strategy_signals_total", "总信号数", ["direction"])
trading_cost = Counter("strategy_commission_total", "累计手续费(元)")

# 风控指标
current_drawdown = Gauge("strategy_current_drawdown_pct", "当前回撤(%)")
var_95 = Gauge("strategy_var_95", "95%置信度VaR")
leverage = Gauge("strategy_leverage_ratio", "当前杠杆倍数")

# 模型性能
model_latency = Histogram("model_inference_latency_ms", "模型推理延迟(ms)",
                           buckets=[10, 20, 50, 100, 200, 500])

# 启动 Prometheus HTTP 服务（单独端口，避免影响交易）
start_http_server(9090)

# 在策略循环中更新指标
def update_strategy_metrics(pnl, position, daily_ret, bench_ret):
    strategy_pnl.set(pnl)
    strategy_position.set(position)
    strategy_daily_return.set(daily_ret)
    benchmark_return.set(bench_ret)
    excess_return.set(daily_ret - bench_ret)
```

---

## <a id="13"></a>学习路线图与资源推荐

### 📅 12周学习计划

```
第 1-2 周：Python 基础        → 变量、控制流、函数、OOP、文件操作
第 3 周   ：Python 进阶        → 生成器、装饰器、异步编程、标准库
第 4-5 周：数据库 + Web前端    → SQL + Redis + HTML/CSS/JS/React
第 6-7 周：Web后端            → FastAPI + JWT + WebSocket + 项目分层
第 8 周   ：数据分析           → NumPy + Pandas + Matplotlib + Seaborn
第 9 周   ：机器学习           → Scikit-learn + 特征工程 + 模型调优
第 10 周  ：深度学习           → PyTorch + Transformers + 迁移学习
第 11 周  ：CV / NLP / LLM    → YOLO + LangChain + RAG + Fine-tuning
第 12 周  ：项目实战 + 部署    → 完整项目 + Docker + CI/CD
```

### 📚 推荐学习资源

**书籍：**
- 《Python编程：从入门到实践》− Eric Matthes（入门首选）
- 《流畅的Python》− Luciano Ramalho（进阶必读）
- 《利用Python进行数据分析》− Wes McKinney（Pandas作者）
- 《Hands-On Machine Learning with Scikit-learn, Keras, and TensorFlow》− Aurélien Géron
- 《Deep Learning with PyTorch》− Eli Stevens et al.

**在线课程：**
- CS50 (Harvard) — 计算机科学导论
- CS231n (Stanford) — 计算机视觉
- CS224n (Stanford) — 自然语言处理
- Fast.ai Practical Deep Learning — 实战导向
- Andrew Ng 深度学习专项课程

**文档与社区：**
- [Python 官方文档](https://docs.python.org/zh-cn/3/)
- [FastAPI 官方文档](https://fastapi.tiangolo.com/zh/)
- [PyTorch 官方教程](https://pytorch.org/tutorials/)
- [HuggingFace 课程](https://huggingface.co/learn)
- [LangChain 文档](https://python.langchain.com/)

**实战平台：**
- Kaggle — 数据科学竞赛
- LeetCode — 算法练习
- GitHub — 开源项目

### 🛠 核心工具清单

| 工具 | 用途 | 备注 |
|------|------|------|
| VS Code | IDE | 首选开发环境 |
| Python 3.12+ | 运行环境 | 使用最新稳定版 |
| uv / pip | 包管理 | uv 速度快10倍+ |
| Docker | 容器化 | 必学 |
| Git | 版本控制 | 必学 |
| PostgreSQL | 关系数据库 | +pgvector 支持向量 |
| Redis | 缓存/消息队列 | 高性能必备 |
| Jupyter | 交互式编程 | 数据探索首选 |
| Weights & Biases | 实验追踪 | ML训练可视化 |
| Ollama | 本地模型运行 | 免费本地LLM |

### ⚡ 关键思维

```
1. 项目驱动学习 — 不要只看不写，每学一个阶段都做一个项目
2. 理解原理 > 记忆API — API随时可查，原理才是核心
3. 善用 AI 编程助手 — 把 AI 当作你的结对编程伙伴
4. 阅读源码 — 优秀的开源项目是最好的教材
5. 持续迭代 — AI 技术日新月异，保持学习的习惯
```

---

> **最后的话：** AI 全栈开发是一个持续学习的旅程。这份指南为你指明了方向，但真正的成长来自于你每天敲下的代码和解决的实际问题。从今天开始，坚持每天编码，12周后你会感谢现在开始的自己。
>
> 祝你学习顺利！🚀
