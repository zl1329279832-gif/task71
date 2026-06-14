# IoT 规则引擎 — JavaScript 过滤脚本规范

> 适用版本：rulegin 当前主分支
> 源文件：`src/main/resources/BasisFuc.js` / `src/main/java/.../filter/MultJsEvaluator.java`

---

## 1. 整体机制

```
┌─────────────────────────────────────────────────────┐
│ Java 侧 (MultJsEvaluator)                          │
│                                                     │
│  1. 构造时通过 Nashorn 引擎加载 BasisFuc.js         │
│     → Sum / SquareSum / Average / Variance 注册到   │
│       ENGINE_SCOPE                                  │
│                                                     │
│  2. 运行时通过 toBindings(Map<String,Integer>)      │
│     把遥测键值对注入同一 ENGINE_SCOPE               │
│                                                     │
│  3. 调用 engine.eval(script, bindings)              │
│     脚本须返回 Boolean，true 表示命中过滤条件       │
└─────────────────────────────────────────────────────┘
```

- **脚本引擎**：Java 8 Nashorn（`ScriptEngineManager().getEngineByName("nashorn")`）
- **加载方式**：`ResourceUtil.getJS("BasisFuc.js")` 从 classpath 读取文件，Nashorn `eval(FileReader)` 一次性执行，函数定义保留在默认 `ScriptContext` 中。
- **变量注入**：`MultJsEvaluator.toBindings()` 取出 `ENGINE_SCOPE` 的 `Bindings`，再把 `Map<String, Integer>` 全部 `putAll` 进去。因此 **BasisFuc.js 中声明的函数** 与 **Java 注入的变量** 共处同一作用域，脚本中可直接按名引用。

---

## 2. 内置函数一览

### 2.1 `Sum(...args)`

| 项目 | 说明 |
|------|------|
| **入参** | 任意个数的数值（通过 `arguments` 可变参数接收） |
| **返回值** | 所有参数的算术和（`Number`）；无参数时返回 `0` |
| **典型用法** | `Sum(a, b) > 100` — 判断两个遥测值之和是否超阈值 |

### 2.2 `SquareSum(...args)`

| 项目 | 说明 |
|------|------|
| **入参** | 任意个数的数值 |
| **返回值** | 所有参数的 **平方和** `Σ(xi²)`（`Number`）；无参数或 `null` 时返回 `-1` |
| **典型用法** | `SquareSum(a, b, c) > 500` |

### 2.3 `Average(...args)`

| 项目 | 说明 |
|------|------|
| **入参** | 任意个数的数值 |
| **返回值** | 算术平均值 `Σ(xi) / n`（`Number`）；无参数或 `null` 时返回 `-1` |
| **典型用法** | `Average(a, b, c) < 30` |

### 2.4 `Variance(...args)`

| 项目 | 说明 |
|------|------|
| **入参** | 任意个数的数值 |
| **返回值** | **总体方差** `Σ(xi - μ)² / n`（`Number`）；无参数或 `null` 时返回 `-1` |
| **计算语义** | 总体方差（除以 `n`），不是样本方差（除以 `n-1`） |
| **典型用法** | `Variance(a, b, c) > 10` |

> **已知缺陷（重要）**：当前 `BasisFuc.js` 中 `Variance` 的实现存在 bug —— 累加差值平方时使用了 `=` 而非 `+=`，导致只保留最后一个元素的 `(xi - μ)²`，结果 **不是** 真正的方差。详见下方「脚本编写禁忌」第 3 条。在此 bug 被修复之前，**不要在生产规则中依赖 `Variance` 的返回值做精确判断**。

---

## 3. Java 侧 Bindings 变量注入详解

### 3.1 注入流程

```java
// KafkaStreamsProcess.punctuate() 中的核心逻辑（简化）：
Map<String, Integer> bindingMap = new HashMap<>();
bindingMap.put("J001", 23);   // 遥测窗口内的第 1 条值
bindingMap.put("J002", 45);   // 遥测窗口内的第 2 条值

// 将 condition 中的 key 占位符替换为实际变量名
// 例：Sum(k1) > 50  →  Sum(J001, J002) > 50
String script = condition.replace(key, "J001,J002");

jsexe.execute(script, MultJsEvaluator.toBindings(bindingMap));
```

### 3.2 关键约束

| 约束 | 说明 |
|------|------|
| **值类型为 `Integer`** | `toBindings` 接收 `Map<String, Integer>`，Nashorn 会自动拆箱为 JS `Number`，但**不支持浮点**。如需 `Double` 须改 Java 签名。 |
| **变量名与 Map key 必须一致** | 脚本中引用 `a`，Map 中就必须有 key `"a"`；否则 Nashorn 抛 `ReferenceError`。 |
| **同一 ENGINE_SCOPE** | 变量与 `BasisFuc.js` 的函数共享作用域——变量名不能和内置函数同名（如不要用 `Sum` 作变量名）。 |
| **返回值须为 Boolean** | `execute(String, Bindings)` 内部强制 `(Boolean) result`，脚本最终表达式必须是布尔值，否则抛 `ClassCastException`。 |

---

## 4. 脚本编写禁忌

### 禁忌 1：使用未用 `var` 声明的变量（全局污染）

Nashorn 中未使用 `var` 声明的变量会泄漏到全局 `ENGINE_SCOPE`，在后续 `eval` 调用中依然存在，导致规则之间互相干扰。

```javascript
// 反例 — 全局污染
sumAV = 0;          // 没有 var，泄漏到全局
result = sumAV / n; // 同上

// 正例
var sumAV = 0;
var result = sumAV / n;
```

> 注意：`BasisFuc.js` 自身的 `Variance` 函数内部就存在此问题（`sumAV` 和 `result` 均未用 `var` 声明）。这意味着多条规则共用同一个 `MultJsEvaluator` 实例时，`Variance` 的中间变量会残留在全局作用域。

### 禁忌 2：变量名与内置函数同名

Bindings 注入在 `ENGINE_SCOPE` 层，与函数定义同级。如果变量名和函数名冲突，函数会被覆盖。

```javascript
// 反例 — 把遥测 key 命名为 "Sum"
// Java 侧: bindingMap.put("Sum", 42);
// 脚本:    Sum(a, b) > 100
// 结果:    TypeError: Sum is not a function

// 正例 — 使用不冲突的变量名
// Java 侧: bindingMap.put("temperature", 42);
// 脚本:    Sum(temperature, humidity) > 100
```

**保留名称列表**（不可用作变量名）：`Sum`、`SquareSum`、`Average`、`Variance`。

### 禁忌 3：信任 `Variance` 的当前返回值

当前实现的关键行：

```javascript
// BasisFuc.js 第 59 行（有 bug）
sumAV = +(arguments[i] - average) * (arguments[i] - average);
//  ↑ 每次循环都覆盖，不是 +=
```

- 赋值号是 `=` 而非 `+=`，循环结束后 `sumAV` 仅保留 **最后一个元素** 的 `(xi - μ)²`。
- 最终 `result = sumAV / len` 并非真正的方差，仅是 `(x_last - μ)² / n`。
- 对 2 个参数碰巧接近正确（因为两项 `(xi - μ)²` 相等），但 3 个及以上参数时结果错误。

```javascript
// 示例：Variance(2, 4, 6)
// 期望方差 = [(2-4)² + (4-4)² + (6-4)²] / 3 = 8/3 ≈ 2.667
// 实际返回 = (6-4)² / 3 = 4/3 ≈ 1.333  ← 错误
```

**在 bug 修复前，请勿在生产环境依赖 `Variance` 做精确告警判断。**

---

## 5. 脚本示例

### 正例 1：温度之和超阈值告警

配置条件：`Sum(temperature) > 200`

```javascript
// Kafka 窗口内收到 3 条温度遥测后，Java 侧注入：
//   J001=80, J002=85, J003=90
// 实际执行的脚本：
Sum(J001, J002, J003) > 200
// → Sum 返回 255，表达式为 true，触发告警
```

### 正例 2：平均湿度低于下限

配置条件：`Average(humidity) < 30`

```javascript
// 窗口内：J001=25, J002=28, J003=35
Average(J001, J002, J003) < 30
// → Average 返回 29.33，表达式为 true
```

### 正例 3：组合条件

```javascript
Sum(a, b) > 100 && Average(a, b) < 80
// 两个条件同时满足才返回 true
```

### 反例 1：脚本返回非 Boolean

```javascript
// 反例 — 返回数值而非布尔值
Sum(a, b)
// Java 侧 (Boolean) result 将抛出 ClassCastException

// 正例 — 必须是比较表达式
Sum(a, b) > 0
```

### 反例 2：引用未注入的变量

```javascript
// 反例 — Java 侧只注入了 a 和 b，脚本中引用了 c
Sum(a, b, c) > 100
// Nashorn 抛出 ReferenceError: "c" is not defined

// 正例 — 确保所有变量均已在 bindingMap 中注入
Sum(a, b) > 100
```

### 反例 3：变量名与函数名冲突

```javascript
// 反例 — 遥测 key 命名为 "Average"，覆盖了内置函数
// bindingMap.put("Average", 50)
Average(a, b) > 30
// TypeError: Average is not a function

// 正例 — 改用 avg_temp 等名称
// bindingMap.put("avg_temp", 50)
Sum(avg_temp, b) > 30
```

---

## 6. 快速参考表

| 函数 | 签名 | 空参返回 | 说明 | 状态 |
|------|------|----------|------|------|
| `Sum` | `Sum(x1, x2, ...)` | `0` | 算术和 | 正常 |
| `SquareSum` | `SquareSum(x1, x2, ...)` | `-1` | 平方和 Σ(xi²) | 正常 |
| `Average` | `Average(x1, x2, ...)` | `-1` | 算术平均值 | 正常 |
| `Variance` | `Variance(x1, x2, ...)` | `-1` | 总体方差（有 bug） | 有缺陷，勿用于生产 |
