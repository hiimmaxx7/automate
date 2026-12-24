---
description: 如何为 If、Else if 和 While 编写条件。
---

# 编写条件的指南

🎥 观看更多教程视频：[点击这里](https://youtu.be/L-w9dT8B2DM)。

> ⚠️ 关于字符串（String）的核心规则：对于文字/字符串类型的数据，你必须将其包裹在双引号 `""` 中（例如：`$name = "admin"`）。对于数字则直接填写。

#### 1. 数学比较运算符（仅适用于数字）

* `>` : 大于。（例如：`$count > 5`）
* `<` : 小于。（例如：`$loopIndex < 10`）
* `>=` : 大于或等于。
* `<=` : 小于或等于。

#### 2. 逻辑比较运算符（同时适用于数字和字符串）

* `=` : 相等。
  * _示例_：`3 = 3` ➡️ `true`
  * _示例_：`"hello" = "hola"` ➡️ `false`
* `!=` : 不相等（等于运算的否定）。
  * _示例_：`3 != 4` ➡️ `true`
  * _示例_：`"hello" != "hello"` ➡️ `false`

#### 3. 字符串（String）处理运算符

* `contains` : 检查前面的字符串是否包含后面的字符串。
  * _示例_：`"ABCD" contains "AB"` ➡️ `true`
  * _示例_：`"AB" contains "ABCD"` ➡️ `false`
* `!contains` : 检查前面的字符串是否 *不* 包含后面的字符串。
  * _示例_：`!"ABCD" contains "AB"` ➡️ `false`
  * _示例_：`!"AB" contains "ABCD"` ➡️ `true`
* `contains "B"`（单独出现在 B 前面时）：检查需要判断的变量或字符串是否为空字符串。
  * _结果_：如果为空则返回 `true`，如果包含数据则返回 `false`。

> 💡 `contains` 区分大小写：`"Hello" contains "hello"` 的结果是 `false`。
>
> ⚠️ 在同一行中把 `!contains` 与 `&&` 或 `||` 组合使用时，脚本可能报错 `Unexpected token '!'`。此时请改用 `contains`（不带 `!`），并拆成嵌套的 If / Else。

#### 4. 检查界面元素（Element）的函数

此函数通过 XPath 路径帮助脚本识别网页上按钮、输入框等的出现情况：

* `hasElement(XPATH)` : 当页面上存在该元素时，条件为真。
* `!hasElement(XPATH)` : 当页面上不存在该元素时，条件为真（`hasElement` 的否定）。

#### 5. 组合多个复杂条件的方法

你可以使用逻辑符号和圆括号 `()` 将多个条件组合在同一行中，以进行分组：

* `&&` : 与（AND）运算（所有条件必须同时为真）。
* `||` : 或（OR）运算（只要有一个条件为真即可）。

编写条件时的实际示例：

*   _情况 1_：检查循环次数是否大于 5，且账户名称是否包含 "abc" 字样：

    ```
    $count > 5 && $name contains "abc"
    ```
*   _情况 2_：检查是否没有出现登录按钮（已登录）或者错误提示变量显示为 "true"：

    ```
    !hasElement(//div[@id='x']) || $error = "true"
    ```