# LaTeX 数学公式 常用语法（纯公式版）
## 一、公式环境
### 1. 行内公式（嵌入正文）
语法：`$表达式$`
示例：`$a+b=1$`  → $a+b=1$

### 2. 单行无编号公式（居中）
```latex
\[
表达式
\]
```
示例：
```latex
\[
x^2 + 2x + 1 = 0
\]
```

### 3. 单行带编号公式
```latex
\begin{equation}
表达式
\end{equation}
```

### 4. 多行对齐公式（最常用，自动编号）
`&` 为对齐位置，`\\` 换行
```latex
\begin{align}
f(x) &= 2x+3 \\
g(x) &= x^2-1
\end{align}
```

### 5. 多行无编号对齐
```latex
\begin{align*}
f(x) &= 2x+3 \\
g(x) &= x^2-1
\end{align*}
```

---
## 二、基础格式：上下标、括号、分式、根式
### 1. 上下标
- 下标：`_`，多字符加 `{}`
  `$x_1,\ y_{n+1}$` → $x_1,\ y_{n+1}$
- 上标：`^`，多字符加 `{}`
  `$x^2,\ e^{x+y}$` → $x^2,\ e^{x+y}$
- 组合：`$a_1^2$` → $a_1^2$

### 2. 分式
- 普通分式：`\frac{分子}{分母}`
  `$\dfrac{1}{2},\ \frac{x+1}{y-2}$` → $\dfrac{1}{2},\ \frac{x+1}{y-2}$
- 紧凑分式：`\tfrac{}{}`（行内小分式）

### 3. 根式
- 平方根：`\sqrt{}`
  `$\sqrt{x^2+1}$` → $\sqrt{x^2+1}$
- 高次根式：`\sqrt[n]{}`
  `$\sqrt[3]{8}$` → $\sqrt[3]{8}$

### 4. 括号
- 普通括号：`( ) [ ] \{ \}`（大括号需转义）
  `$\{a,b\},\ [0,1]$` → $\{a,b\},\ [0,1]$
- 自适应大小括号（随内容缩放）：`\left( \right)`
  `$\left(\dfrac{x}{y}\right)$` → $\left(\dfrac{x}{y}\right)$

---
## 三、常用运算符号
### 1. 四则与关系符
```latex
+  -  *  \cdot  \times  \div    % 加、减、星号、点乘、叉乘、除
=  \neq  >  <  \ge  \le         % 等于、不等、大于、小于、大于等于、小于等于
\approx  \equiv                  % 约等于、恒等于
```
示例：$a\cdot b,\ a\times b,\ a\div b,\ a\ge b,\ a\le b,\ a\neq b$

### 2. 绝对值、模
- 绝对值：`\lvert \rvert`
  `$\lvert x-1 \rvert$` → $\lvert x-1 \rvert$
- 模：`\mid` / `\Vert \Vert`
  `$\Vert \boldsymbol{a} \Vert$` → $\Vert \boldsymbol{a} \Vert$

### 3. 加减连项、省略号
```latex
\cdots   % 居中省略号（公式通用）
\ldots   % 底线省略号
```
示例：$a_1+a_2+\cdots+a_n$

---
## 四、求和、积分、极限、连乘
### 1. 求和 \sum
```latex
% 行内
$\sum_{i=1}^n i$
% 独立公式（上下限自动上下排布）
\[
\sum_{k=1}^{\infty} \frac{1}{k^2}
\]
```
效果：$\sum_{i=1}^n i \quad \displaystyle\sum_{k=1}^{\infty} \frac{1}{k^2}$

### 2. 连乘 \prod
```latex
\[
\prod_{i=1}^n x_i
\]
```
$\prod_{i=1}^n x_i$

### 3. 积分 \int
```latex
\int        % 单积分
\iint       % 二重积分
\iiint      % 三重积分
\oint       % 环路积分
```
示例：
```latex
\[
\int_{0}^{1} f(x)dx,\quad \iint_D f(x,y)dxdy
\]
```
$\displaystyle\int_{0}^{1} f(x)dx,\quad \iint_D f(x,y)dxdy$

### 4. 极限 \lim
```latex
\[
\lim_{x \to \infty} \left(1+\frac{1}{x}\right)^x
\]
```
$\displaystyle\lim_{x \to \infty} \left(1+\frac{1}{x}\right)^x$

---
## 五、三角函数、指数对数
### 1. 三角函数（自带正体）
```latex
\sin \cos \tan \cot \sec \csc
\arcsin \arccos \arctan
```
示例：$\sin x,\ \cos^2 x,\ \tan(x+y)$

### 2. 指数、对数
```latex
\exp{}      % 指数函数
\ln \log \lg% 对数
```
示例：$\exp(x),\ \ln x,\ \log_2 x$

---
## 六、向量、矩阵、行列式
### 1. 向量
```latex
\vec{a}         % 箭头向量
\overrightarrow{AB} % 长箭头
\boldsymbol{a}   % 粗体向量（推荐，需 amsmath）
```
$\vec{a},\ \overrightarrow{AB},\ \boldsymbol{a}$

### 2. 矩阵（matrix 无框 / pmatrix 圆括号 / bmatrix 方括号）
```latex
% 无框矩阵
\[
\begin{matrix}
1 & 2 \\
3 & 4
\end{matrix}
\]

% 圆括号矩阵
\[
\begin{pmatrix}
1 & 2 \\
3 & 4
\end{pmatrix}
\]

% 方括号矩阵
\[
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\]
```

### 3. 行列式（竖线 vmatrix）
```latex
\[
\begin{vmatrix}
a & b \\
c & d
\end{vmatrix}
\]
```

---
## 七、分段函数
使用 `cases` 环境：
```latex
\[
f(x)=
\begin{cases}
x+1, & x>0 \\
0,   & x=0 \\
x-1, & x<0
\end{cases}
\]
```

---
## 八、希腊字母（高数/线代高频）
小写：
`$\alpha \beta \gamma \delta \varepsilon \zeta \eta \theta$`
`$\iota \kappa \lambda \mu \nu \xi \pi \rho$`
`$\sigma \tau \upsilon \phi \chi \psi \omega$`
$\alpha \beta \gamma \delta \varepsilon \zeta \eta \theta$
$\iota \kappa \lambda \mu \nu \xi \pi \rho$
$\sigma \tau \upsilon \phi \chi \psi \omega$

大写（首字母大写）：
`$\Gamma \Delta \Theta \Lambda \Xi \Pi \Sigma \Phi \Psi \Omega$`
$\Gamma \Delta \Theta \Lambda \Xi \Pi \Sigma \Phi \Psi \Omega$
---
## 九、集合、数理逻辑符号
```latex
\in \notin        % 属于、不属于
\subset \supset   % 子集、超集
\cup \cap         % 并集、交集
\emptyset         % 空集
\forall \exists   % 任意、存在
\Rightarrow \Leftrightarrow  % 推出、等价
```
示例：$x\in A,\ A\cup B,\ A\cap B,\ \emptyset,\ \forall x,\ \exists y$

---
## 十、补充常用符号
```latex
\infty      % 无穷大 ∞
\partial    % 偏导 ∂
\nabla      % 梯度 ∇
\propto     % 正比于 ∝
\deg        % 角度 °
```
示例：$\infty,\ \frac{\partial f}{\partial x},\ \nabla f$

---
## 前置依赖包（必加）
放在文档开头导言区：
```latex
\usepackage{amsmath,amssymb}
```