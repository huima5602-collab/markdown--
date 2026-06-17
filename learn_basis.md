# <center><font face='仿宋' color=orange> Markdown基本语法</font><center>
## <div style="text-align:right; font-family:'仿宋'; color:orange;">马哥2026.4.11</div>
### 二、基本用法
1. **标题**
    #一级字体
    ##二级标题
1. **引用**
    > 引用内容一级引用
    >> 引用内容二级引用
    >>> 引用内容三级引用

2. **列表**
   1. 无序列表
       - 列表1
       + 列表2
       * 列表3
   2. 有序列表
   3. 嵌套
   4. Todolist
        - [x] a
        - [x] b
        - [x] c
3. **表格**
    | 姓名  | 年龄  | 性别  |
    | :---: | :---: | :---: |
    | 张三  |  18   |  男   |
    | 李四  |  20   |  女   |
    | 王五  |  22   |  男   |


    |  表头   | 表头  |
    |  ----  | ----  |
    | 单元格  | 单元格 |
    | 单元格  | 单元格 |

4. **段落**
    - 换行：两个空格+回车
    - abc
    - 分割线：三个以上-或*，推荐*
    - 字体
        |         字体         |     代码      |
        | :------------------: | :-----------: |
        |         斜体         |    *斜体*     |
        |         粗体         |   **粗体**    |
        |        粗斜体        | ***粗斜体***  |
        |         高亮         |   ==高亮==    |
        | 删除（左右各用2个~） |   ~~删除~~    |
        |        下划线        | <u>下划线</u> |
    ********************
    - 脚注
        请大家多多三连[^1]支持!!!
    ********************
5. **代码**
   ```
   a=1
   b=2
   print(a+b)
   ```

   `print(a+b)`
6. **超链接**
   [bilibili](https://www.bilibili.com/)
7. **图片**
   - 使用图床保存图片并实现插入
        [路过图床]（https://imgse.com）  
        [![pe0N99e.png](https://s41.ax1x.com/2026/04/11/pe0N99e.png)](https://imgchr.com/i/pe0N99e)
        
        ![我的图片](./QQ20260324-095344.png)
        <center>为什么

        <p align="center">
        <img src="./QQ20260324-095344.png" alt="我的图片" />
        </p>        </center>
        <center>我的图片

        <a href="https://imgchr.com/i/pe0N99e"><img src="https://s41.ax1x.com/2026/04/11/pe0N99e.png" alt="pe0N99e.png" border="0" width='50%'/></a>

8. **latex公式**
    - 行内公式
        $f(x)=ax+b$
    - 块内显示数学表达式
        $$
        \begin{Bmatrix}
        a&b\\
        c&d
        \end{Bmatrix}
        $$
    - **html/css语法**

9.  **流程图**
    ```mermaid
    graph LR
    A-->B






[^1]:https://www.bilibili.com/video/BV1Yb411a7TY/?spm_id_from=333.999.0.0&vd_source=5b5b6d6c9f7f5c0b5f8f5c0b5f8f5c0b
[链接]：https://www.bilibili.com/video/BV1Yb411a7TY/?spm_id_from=333.999.0.0&vd_source=5b5b6d6c9f7f5c0b5f8f5c0b5f8f5c0b

$$
\frac{x^9}{y^{2}}
$$

$x_{2+y+p*q}$
$\sqrt{x^{9}}$
$\sqrt[9]{\{[(x_{y*k}+99*89)+y^{72}]}\}$

$$
\neq 不等于 \\
\approx 约等于 \\
\leq 小于等于 \\
\geq 大于等于 \\
\times 乘以 \\
\div 除以 \\
\pm 正负 \\
\sum_{i=1}^{n} \frac{1}{i} 累加 \\
\prod_{i=1}^{n} \frac{1}{i} 累乘 \\
\coprod_{i=1}^{n} \frac{1}{i} 累除 \\
$$
$$
90^\circ \\
\sin\cos\tan \\
\sin{90}
\int_{a}^{b} \\
\lim_{x\to 0} \\
\frac{dy}{dx} \\
\frac{\partial y}{\partial x} \\
\frac{\partial^2 y}{\partial x^2} \\
\frac{\partial^3 y}{\partial x^3} \\
\frac{\partial^4 y}{\partial x^4} \\
y\prime\\
\log\\
\alpha\\
\beta\\
\gamma\\
\delta\\
\epsilon\\
\zeta\\
\eta\\
\theta\\
\iota\\
\kappa\\
\lambda\\
\mu\\
\nu\\
\xi\\
\pi\\
\rho\\
\sigma\\
\tau\\
\upsilon\\
\phi\\
\chi\\
\psi\\
\omega\\
$$

$$
\int_{0}^{1} x^2 dx=\frac{1}{3} \\
\lim_{0\rightarrow+\infty}\frac{1}{n}\\
\sum_{i=1}^{n} \frac{1}{x_n}=f(x)=\frac{1}{x_1}+\frac{1}{x_2}+\frac{1}{x_3}+\cdots+\frac{1}{x_n}
$$

