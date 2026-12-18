[← 返回目录](2026/pdf-reference-1-7-zh/README.md)

<a id="sec-B"></a>

# 附录 B：Type 4 函数中的操作符

本附录汇总可出现在 Type 4 函数中的 PostScript 操作符，如[第 3.9.4 节](2026/pdf-reference-1-7-zh/04-第3章-语法.md#sec-3.9.4)“Type 4（PostScript 计算器）函数”所述。有关这些操作符的详细信息，请参见《PostScript Language Reference, Third Edition》。

<a id="sec-B.1"></a>

## B.1 算术操作符

| 操作数 | 操作符 | 结果 | 说明 |
| --- | --- | --- | --- |
| `num1 num2` | `add` | `sum` | 返回 num1 加 num2 |
| `num1 num2` | `sub` | `difference` | 返回 num1 减 num2 |
| `num1 num2` | `mul` | `product` | 返回 num1 乘 num2 |
| `num1 num2` | `div` | `quotient` | 返回 num1 除以 num2 |
| `int1 int2` | `idiv` | `quotient` | 返回 int1 除以 int2 的整数商 |
| `int1 int2` | `mod` | `remainder` | 返回 int1 除以 int2 后的余数 |
| `num1` | `neg` | `num2` | 返回 num1 的负值 |
| `num1` | `abs` | `num2` | 返回 num1 的绝对值 |
| `num1` | `ceiling` | `num2` | 返回 num1 的向上取整值 |
| `num1` | `floor` | `num2` | 返回 num1 的向下取整值 |
| `num1` | `round` | `num2` | 将 num1 舍入到最接近的整数 |
| `num1` | `truncate` | `num2` | 去掉 num1 的小数部分 |
| `num` | `sqrt` | `real` | 返回 num 的平方根 |
| `angle` | `sin` | `real` | 返回 angle 度数的正弦 |
| `angle` | `cos` | `real` | 返回 angle 度数的余弦 |
| `num den` | `atan` | `angle` | 返回 num/den 的反正切（以度为单位） |
| `base exponent` | `exp` | `real` | 求 base 的 exponent 次幂 |
| `num` | `ln` | `real` | 返回自然对数（以 e 为底） |
| `num` | `log` | `real` | 返回常用对数（以 10 为底） |
| `num` | `cvi` | `int` | 转换为整数 |
| `num` | `cvr` | `real` | 转换为实数 |

<a id="sec-B.2"></a>

## B.2 关系、布尔和按位操作符

| 操作数 | 操作符 | 结果 | 说明 |
| --- | --- | --- | --- |
| `any1 any2` | `eq` | `bool` | 测试是否相等 |
| `any1 any2` | `ne` | `bool` | 测试是否不相等 |
| `num1 num2` | `gt` | `bool` | 测试是否大于 |
| `num1 num2` | `ge` | `bool` | 测试是否大于或等于 |
| `num1 num2` | `lt` | `bool` | 测试是否小于 |
| `num1 num2` | `le` | `bool` | 测试是否小于或等于 |
| `bool1 \| int1 bool2 \| int2` | `and` | `bool3 \| int3` | 执行逻辑与 / 按位与 |
| `bool1 \| int1 bool2 \| int2` | `or` | `bool3 \| int3` | 执行逻辑或 / 按位包含或 |
| `bool1 \| int1 bool2 \| int2` | `xor` | `bool3 \| int3` | 执行逻辑异或 / 按位异或 |
| `bool1 \| int1` | `not` | `bool2 \| int2` | 执行逻辑非 / 按位非 |
| `int1 shift` | `bitshift` | `int2` | 对 int1 执行按位移位（正数表示左移） |
| `–` | `true` | `true` | 返回布尔值 true |
| `–` | `false` | `false` | 返回布尔值 false |

<a id="sec-B.3"></a>

## B.3 条件操作符

| 操作数 | 操作符 | 结果 | 说明 |
| --- | --- | --- | --- |
| `bool { expr }` | `if` | `–` | 若 bool 为 true，则执行 expr |
| `bool { expr1 } { expr2 }` | `ifelse` | `–` | 若 bool 为 true 则执行 expr1，否则执行 expr2 |

<a id="sec-B.4"></a>

## B.4 堆栈操作符

| 操作数 | 操作符 | 结果 | 说明 |
| --- | --- | --- | --- |
| `any` | `pop` | `–` | 丢弃栈顶元素 |
| `any1 any2` | `exch` | `any2 any1` | 交换栈顶两个元素 |
| `any` | `dup` | `any any` | 复制栈顶元素 |
| `any1 … anyn n` | `copy` | `any1 … anyn any1 … anyn` | 复制栈顶 n 个元素 |
| `anyn … any0 n` | `index` | `anyn … any0 anyn` | 复制任意元素 |
| `anyn−1 … any0 n` | `j roll` | `any( j−1) mod n … any0 anyn−1 … anyj mod n` | 将 n 个元素向上滚动 j 次 |
