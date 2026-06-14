# IoT 规则引擎 — JavaScript 过滤脚本编写规范

> 适用文件：`src/main/resources/BasisFuc.js`
> 运行时：Oracle Nashorn（`javax.script.ScriptEngineManager` → `nashorn`）
> Java 加载入口：`com.github.rulegin.core.filter.MultJsEvaluator`

---

## 1. 运行原理概览

```
┌──────────────────────────────────────────────────────────────┐
│  MultJsEvaluator 构造                                        │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  engine = ScriptEngineManager.getEngineByName("nashorn")│  │
│  │  engine.eval(new FileReader("BasisFuc.js"))             │  │
│  │  defaultCtx = engine.getContext()   // 静态、共享        │  │
│  └────────────────────────────────────────────────────────┘  │
│                          ▼                                    │
│  toBindings(Map<String,Integer> map)                         │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Bindings bi = defaultCtx.getBindings(ENGINE_SCOPE)     │  │
│  │  bi.putAll(map)   // 设备指标以变量形式注入               │  │
│  └────────────────────────────────────────────────────────┘  │
│                          ▼                                    │
│  execute(String script, Bindings bindings)                   │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Object result = engine.eval(script, bindings)          │  │
│  │  // result 被强制转型为 Boolean，true = 命中规则          │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**关键链路：**

1. `BasisFuc.js` 在 `MultJsEvaluator` 构造时被 **一次性加载** 到 Nashorn 引擎中，其中的 `Sum`、`SquareSum`、`Average`、`Variance` 成为引擎作用域内的全局函数。
2. Java 侧通过 `toBindings()` 将设备指标 Map（如 `{"temperature": 28, "humidity": 65}`）注入到 `ENGINE_SCOPE` 的 `Bindings` 对象中。
3. 运维在配置页编写的脚本字符串（如 `Sum(a, b) > 100`）会被 `engine.eval(script, bindings)` 执行。脚本中可以直接引用 Bindings 中的变量名，就像它们是 JS 全局变量一样。
4. 脚本最终表达式必须求值为 **Boolean**——Java 侧会将返回值强转为 `(Boolean)`，`true` 表示规则命中。

---

## 2. 内置函数一览

所有函数均定义在 `BasisFuc.js` 中，采用 `var FuncName = function() { ... }` 形式声明，通过 `arguments` 对象接收 **可变数量** 的参数。

| 函数 | 用途 | 入参 | 返回值 | 空参数行为 |
|------|------|------|--------|-----------|
| `Sum` | 求和 | 任意数量 `number` | 所有参数之和 (`number`) | 返回 `0`（未做空检查） |
| `SquareSum` | 平方和 | 任意数量 `number` | 所有参数的平方之和 (`number`) | 返回 `-1` |
| `Average` | 算术平均 | 任意数量 `number` | 参数之和 / 参数个数 (`number`) | 返回 `-1` |
| `Variance` | 方差（**有缺陷，见下文**） | 任意数量 `number` | 总体方差 (`number`) | 返回 `-1` |

### 2.1 Sum

```javascript
var Sum = function () {
    var sum = 0;
    for (var i = 0; i < arguments.length; ++i)
        sum += arguments[i];
    return sum;
}
```

- **入参约定**：任意数量的数值型参数。
- **返回值**：所有参数相加的结果。
- **注意**：无空参数保护。`Sum()` 不传参数时返回 `0`，不会返回 `-1`。

### 2.2 SquareSum

```javascript
var SquareSum = function () {
    if (arguments === null || arguments.length === 0)
        return -1;
    // ...
    for (var i = 0; i < len; i++) {
        sqrsum = sqrsum + arguments[i] * arguments[i];
    }
    return sqrsum;
}
```

- **入参约定**：至少 1 个数值型参数。
- **返回值**：所有参数的平方之和。空参数时返回 `-1` 作为哨兵值。

### 2.3 Average

```javascript
var Average = function () {
    if (arguments === null || arguments.length === 0)
        return -1;
    // ...
    return sum / len;
}
```

- **入参约定**：至少 1 个数值型参数。
- **返回值**：算术平均值。空参数时返回 `-1`。

### 2.4 Variance（⚠️ 存在已知缺陷）

```javascript
var Variance = function () {
    if (arguments === null || arguments.length === 0)
        return -1;
    var sum = 0;
    var len = arguments.length;
    for (var i = 0; i < arguments.length; ++i)
        sum += arguments[i];
    var average = sum / len;
    for (var i = 0; i < arguments.length; ++i)
        sumAV = +(arguments[i] - average) * (arguments[i] - average);  // BUG
    result = sumAV / len;
    return result;
}
```

**已知缺陷（请勿依赖此函数的计算结果）：**

| # | 缺陷 | 影响 |
|---|------|------|
| 1 | 累加使用 `=` 而非 `+=`（第 59 行 `sumAV = ...`） | 每次循环都 **覆盖** 上一次的结果，最终 `sumAV` 只保留了 **最后一个** 元素的偏差平方，而非所有元素偏差平方之和。计算结果不是真正的方差。 |
| 2 | `sumAV` 未用 `var` 声明 | 在 Nashorn 中会成为引擎作用域的全局变量，多次调用 `Variance` 时残留值可能干扰后续脚本。 |
| 3 | `result` 未用 `var` 声明 | 同上，污染全局作用域。 |

**正确方差应为**：`Σ(xi - μ)² / N`，当前实现仅返回 `(xN - μ)² / N`（最后一个元素的偏差平方除以 N）。

> **建议**：在规则脚本中 **避免使用** `Variance`，如需方差计算请在脚本中自行实现正确版本，或联系开发团队修复 `BasisFuc.js`。

---

## 3. Java 侧 Bindings 变量注入机制

### 3.1 注入方式

```java
// MultJsEvaluator.toBindings()
public static Bindings toBindings(Map<String, Integer> map) {
    Bindings bi = defaultCtx.getBindings(ScriptContext.ENGINE_SCOPE);
    bi.putAll(map);       // Map 的 key → JS 变量名, value → JS 变量值
    return bi;
}
```

- Map 的 **key**（String 类型）成为脚本中可直接引用的 **变量名**。
- Map 的 **value**（Integer 类型）是对应的数值。
- 这些变量注入在 `ENGINE_SCOPE`（优先级高于 `GLOBAL_SCOPE`），与 `BasisFuc.js` 中定义的函数共处同一个作用域。

### 3.2 调用约定

假设 Java 侧注入了 `{"a": 10, "b": 20}`，运维在配置页可以写：

```javascript
// 直接引用 Bindings 变量
Sum(a, b) > 25          // → true  (10 + 20 = 30 > 25)
Average(a, b) > 12      // → true  ((10 + 20) / 2 = 15 > 12)
```

### 3.3 注意事项

| 项目 | 说明 |
|------|------|
| 变量名区分大小写 | `a` 和 `A` 是不同的变量，必须与 Map 的 key 完全一致 |
| 值为 `Integer` | Java 侧目前只注入 `Integer`，JS 中会被 Nashorn 自动转为 `number`，但注意精度 |
| 共享 `ScriptContext` | `defaultCtx` 是 **static** 的，意味着同一 JVM 中所有 `MultJsEvaluator` 实例共享同一个上下文，Bindings 可能相互覆盖 |
| 脚本结果必须是 Boolean | Java 侧 `(Boolean) result` 强转，如果脚本返回非 Boolean（如数字），会抛 `ClassCastException` |

---

## 4. 脚本编写禁忌

### 禁忌 1：不要在脚本中声明或修改全局变量

Nashorn 的 `ENGINE_SCOPE` 是所有脚本共享的。如果你在脚本里写了 `var threshold = 50` 或直接写 `threshold = 50`，这个变量会 **残留** 在引擎上下文中，影响同一 JVM 内其他规则的后续执行。

### 禁忌 2：不要依赖 Variance 的计算结果

如 §2.4 所述，当前 `Variance` 实现有累加覆盖的缺陷，计算结果不是真正的方差。

### 禁忌 3：脚本最终表达式必须返回 Boolean

Java 侧对 `engine.eval()` 的返回值做 `(Boolean)` 强转。如果脚本最后一行是一个数值表达式（如 `Sum(a, b)`），会抛出 `ClassCastException` 导致规则引擎异常。务必用比较运算符包裹。

### 禁忌 4：不要依赖 `-1` 哨兵值的空参数行为

`SquareSum`、`Average`、`Variance` 在空参数时返回 `-1`。如果你在条件判断中使用 `Average() > -1`，它恒为 `false`（因为 `-1 > -1` 不成立），但这属于利用实现细节而非设计契约，后续可能变更。

### 禁忌 5：注意运算符优先级

`Sum(a, b) > 10 && Average(c, d) < 5` 本身没有问题，但不要写成 `Sum(a > 10, b)`——`a > 10` 会先求值为 `true`/`false`，在 Nashorn 中被当作 `1`/`0` 参与求和，语义完全错误。

---

## 5. 正例与反例

### 正例 1：基本阈值判断

```javascript
// 场景：温度传感器 a、b，当两者之和超过 100 时触发告警
// Java 注入: {"a": 55, "b": 60}

Sum(a, b) > 100
// 求值: 55 + 60 = 115 > 100 → true ✓
```

### 正例 2：复合条件

```javascript
// 场景：多个传感器均值超阈值 且 单个传感器不低于下限
// Java 注入: {"temp1": 78, "temp2": 82, "temp3": 75}

Average(temp1, temp2, temp3) > 70 && temp1 > 50 && temp2 > 50 && temp3 > 50
// 求值: Average = 78.33 > 70 → true, 各传感器 > 50 → true ✓
```

### 正例 3：自行实现正确的方差计算

```javascript
// 场景：需要判断 3 个传感器读数的离散程度
// Java 注入: {"s1": 10, "s2": 20, "s3": 30}

(function() {
    var arr = [s1, s2, s3];
    var n = arr.length;
    var sum = 0;
    for (var i = 0; i < n; i++) sum += arr[i];
    var avg = sum / n;
    var sqDiffSum = 0;
    for (var i = 0; i < n; i++) sqDiffSum += (arr[i] - avg) * (arr[i] - avg);
    return sqDiffSum / n;
})() > 50
// 方差 = ((100+0+100)/3) = 66.67 > 50 → true ✓
```

### 反例 1：脚本返回非 Boolean（❌ ClassCastException）

```javascript
// 错误：返回的是 number，不是 boolean
Sum(a, b)
// Java 侧: (Boolean) result → ClassCastException!
```

### 反例 2：使用有缺陷的 Variance（❌ 结果不可靠）

```javascript
// 错误：Variance 实现有 bug，结果不是真正的方差
Variance(a, b, c) > 10
// 实际只计算了 (c - avg)² / 3，而非三个元素的方差
```

### 反例 3：污染全局作用域（❌ 影响其他规则）

```javascript
// 错误：未用 var 声明变量，泄漏到 ENGINE_SCOPE
threshold = 100;
Sum(a, b) > threshold
// threshold 变量会残留在 Nashorn 引擎上下文中，
// 后续其他规则脚本如果也用了 threshold 变量名，将被污染
```

---

## 6. 速查表

| 你想做什么 | 正确写法 | 错误写法 |
|-----------|---------|---------|
| 两值之和是否超标 | `Sum(a, b) > 100` | `Sum(a > 100, b)` |
| 多点均值是否超标 | `Average(a, b, c) > 50` | `var avg = Average(a,b,c); avg > 50`（声明全局变量） |
| 单点值是否越限 | `a > 80` | `a` （未返回 Boolean） |
| 计算方差 | 用 IIFE 自行实现（见正例 3） | `Variance(a, b, c)`（结果有误） |
| 组合多个条件 | `Sum(a,b) > 50 && c < 10` | `Sum(a,b) > 50; c < 10`（`;` 只取最后一个表达式） |
