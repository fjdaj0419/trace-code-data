# 教学示例：跟着同一篇文章走完 Day 4

本文件是表达方式参考。用于演示词频向量化、卡方筛选和 PCA 的完整串讲，不把这些算法固定为其他课程的必学步骤。

## 范围和数据依据

只串当前讨论的 Day 4 三个函数及其配套保存函数，不扩展到 Day 1～3。下面是四篇人工构造的短文章；次数、p 值和 PCA 输出已经用原版函数实际计算过。数值表按需要舍入。

为了让次数一眼可数，这里用 TF；实际课程使用 TF-IDF 时需明确改动，不能沿用这些整数结果。

| 行号 | body_sw | label |
|---|---|---|
| 0 | football football football today | 足球类 |
| 1 | football football today | 足球类 |
| 2 | oven oven oven oven today | 做饭类 |
| 3 | oven oven today | 做饭类 |

输入 `df` 是 4 行 × 2 列的 DataFrame。`body_sw` 是字符串列，`label` 是类别列。football、oven、today 分别表示足球、烤箱、今天。

以下 `OUT` 代表已有的输出目录字符串，末尾带 `/`；实际核算使用临时目录，没有覆盖课程模型。先定义配套函数，再定义三个主函数，最后运行调用链。

## 1. 调用 xform_fun：文字变数字

```python
x_data = xform_fun(df, 'body_sw', 'tf', 1, 1, OUT)
```

| 形参 | 实参 | 类型和作用 |
|---|---|---|
| df_in | df | DataFrame，整张输入表 |
| col_n | 'body_sw' | str，文本列名 |
| sw_in | 'tf' | str，选择词频计数 |
| m | 1 | int，最短词组长度 |
| n | 1 | int，最长词组长度 |
| o_p | OUT | str，保存目录 |

源码如下：

```python
def xform_fun(df_in, col_n, sw_in, m, n, o_p):
    from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer
    import pandas as pd

    if sw_in == 'tf':
        cv = CountVectorizer(ngram_range=(m, n))
    else:
        cv = TfidfVectorizer(ngram_range=(m, n))

    x_data = pd.DataFrame(
        cv.fit_transform(df_in[col_n]).toarray())

    x_data.columns = cv.get_feature_names_out()
    x_data.index = df_in['label']
    write_pickle(cv, sw_in, o_p)
    return x_data
```

`def` 准备处理步骤，调用时才进入函数体。两条 import 取来向量化工具和表格工具，`pd` 是 pandas 的短名字。

本次 `sw_in == 'tf'` 成立，进入 if，准备 `CountVectorizer` 对象 `cv`。其配置是只统计单个词；此时还没有学过文本。else 对应 TF-IDF 分支，本次跳过。

`df_in[col_n]` 按列名取出一条 Series，不是固定取第一列：

```text
0  football football football today
1  football football today
2  oven oven oven oven today
3  oven oven today
```

`cv.fit_transform(...)` 从全部文本学习词表，词与列位置对应为 football→0、oven→1、today→2；再把每篇文章变成次数，返回稀疏矩阵。`cv` 此时记住了词表。

`.toarray()` 把稀疏结果展开为数字数组：

```python
[[3, 0, 1],
 [2, 0, 1],
 [0, 4, 1],
 [0, 2, 1]]
```

`pd.DataFrame(...)` 把数组装成 `x_data`，形状是 4×3，初始行列名都是默认编号。

`get_feature_names_out()` 取得词名；赋给 `.columns` 只改列标签，数字不变。赋给 `.index` 的类别也只改行标签，不会把同类文章合并：

| label | football | oven | today |
|---|---:|---:|---:|
| 足球类 | 3 | 0 | 1 |
| 足球类 | 2 | 0 | 1 |
| 做饭类 | 0 | 4 | 1 |
| 做饭类 | 0 | 2 | 1 |

`write_pickle(cv, sw_in, o_p)` 保存学好的工具为 `tf.pkl`，表格不变。`return x_data` 把内部表交给外部调用左边的 `x_data`。

## 2. 调用 chi_fun：取出符合条件的原列

```python
x_chi, selector = chi_fun(
    x_data, df['label'], len(x_data.columns), OUT, 'chi', 0.05
)
```

| 形参 | 具体值和类型 | 作用 |
|---|---|---|
| df_in | x_data，DataFrame，4×3 | 输入数字表 |
| lab_in | df['label']，Series，4个类别 | 每篇文章的正确答案 |
| k_in | 3，int | 先保留全部3列 |
| p_in | OUT，str | 保存位置 |
| n_in | 'chi'，str | 保存名称 |
| stat_sig | 0.05，float | p值门槛 |

这里的 `df_in` 是数字表，与上一个函数中同名参数接收的文本表不同。`len(x_data.columns)` 数的是特征列，不是文章数。

```python
def chi_fun(df_in, lab_in, k_in, p_in, n_in, stat_sig):
    from sklearn.feature_selection import chi2, SelectKBest
    import pandas as pd

    feat_sel = SelectKBest(score_func=chi2, k=k_in)
    dim_data = pd.DataFrame(feat_sel.fit_transform(df_in, lab_in))
    p_val = pd.DataFrame(list(feat_sel.pvalues_))
    p_val.columns = ['pval']
    feat_index = list(p_val[p_val.pval <= stat_sig].index)
    dim_data = dim_data[feat_index]
    feature_names = df_in.columns[feat_index]
    dim_data.columns = feature_names
    write_pickle(feat_sel, n_in, p_in)
    write_pickle(dim_data, 'chi_data_' + n_in, p_in)
    return dim_data, feat_sel
```

import 取来卡方打分函数、选择器和表格工具。`feat_sel` 最初是未学习的 SelectKBest 对象，规则是 chi2 打分、保留3列。

`fit_transform(df_in, lab_in)` 对照数字和类别计算分数、p值，再按 k 选列。本次全部保留，且保留原列顺序。外面的 DataFrame 把数组装成 `dim_data`，行列标签恢复为默认编号，但数值和文章顺序保持不变。

`feat_sel.pvalues_` 记录原始所有特征的p值；`list` 装成列表；DataFrame 装成一列；`.columns = ['pval']` 把唯一的列命名为 pval。

| 行号 | pval | 对应原词，辅助说明 |
|---|---:|---|
| 0 | 0.025347 | football |
| 1 | 0.014306 | oven |
| 2 | 1.000000 | today |

注意：`p_val` 的一行对应一个词，不再是一篇文章；上表最后一列是讲解辅助，不在源码生成的 `p_val` 中。

这条嵌套语句从内向外读：

```python
feat_index = list(p_val[p_val.pval <= stat_sig].index)
```

```text
p_val.pval <= 0.05 → [True, True, False]
p_val[上述条件]    → 留下第0、1行
.index            → 取出原行号0、1
list(...)         → feat_index = [0, 1]
```

`feat_index` 是 list，记录符合门槛的特征位置。随后 `dim_data[feat_index]` 取出数字列0、1，舍弃列2：

```python
[[3, 0],
 [2, 0],
 [0, 4],
 [0, 2]]
```

`feature_names = df_in.columns[feat_index]` 得到包含 football、oven 的列名 Index。把它赋给 `dim_data.columns`，得到：

| 行号 | football | oven |
|---|---:|---:|
| 0 | 3 | 0 |
| 1 | 2 | 0 |
| 2 | 0 | 4 |
| 3 | 0 | 2 |

这里删除的是列，4篇文章都保留，留下的次数没重算。

两条保存语句分别保存 `feat_sel` 为 `chi.pkl`、保存 `dim_data` 为 `chi_data_chi.pkl`。字符串 `chi_data_` 和 `n_in` 拼接出第二个名称。保存不修改表。

`return dim_data, feat_sel` 按位置交回：

```text
dim_data → x_chi：筛选后的4×2表
feat_sel → selector：保存打分和k规则的工具对象
```

原版在 k 小于全部列数时，手动取列可能位置错配，所以本例保持 k=总列数。p值过滤没有写回选择器规则；单独 `selector.transform()` 不保证与手动筛过的 `x_chi` 相同。

## 3. 调用 pca_fun：把多列组合成新列

```python
x_pca = pca_fun(x_chi, 1, OUT)
```

`df_in` 接到4×2的 `x_chi`；整数 `x_v=1` 决定输出1列；字符串 `o_p=OUT` 指定保存目录；外部 `x_pca` 接最终返回表。这里没有类别参数。

```python
def pca_fun(df_in, x_v, o_p):
    from sklearn.decomposition import PCA
    import pandas as pd
    #https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html

    pca = PCA(n_components=x_v)
    dim_red_t = pd.DataFrame(pca.fit_transform(df_in))

    exp_var = sum(pca.explained_variance_ratio_)
    print(exp_var)
    write_pickle(pca, 'pca', o_p)
    return dim_red_t
```

def 接收参数；import 取来 PCA 和表格工具。`#https://...` 这一行是原版的参考资料链接注释，不执行，也不改变数据。

`pca = PCA(n_components=x_v)` 创建配置为输出1列的 PCA 对象。这时 `pca` 尚未学习输入数据。

下面这一行从内向外展开：

```python
dim_red_t = pd.DataFrame(pca.fit_transform(df_in))
```

fit 从全部4行学习组合方式。两列平均值为：

```text
football：(3+2+0+0)/4 = 1.25
oven：    (0+0+4+2)/4 = 1.50
```

先减去各列平均值，得到中心化数据：

| 行号 | football减平均值 | oven减平均值 |
|---|---:|---:|
| 0 | 1.75 | -1.50 |
| 1 | 0.75 | -1.50 |
| 2 | -1.25 | 2.50 |
| 3 | -1.25 | 0.50 |

本次学习到的组合权重约为 `[-0.603074, 0.797685]`。transform 按这套规则转换每一行。例如第0行：

```text
1.75 × (-0.603074) + (-1.50) × 0.797685
≈ -2.251908
```

完整数组约为：

```python
[[-2.251908],
 [-1.648833],
 [ 2.748055],
 [ 1.152685]]
```

不同环境若将整条主成分方向取反，可能整列同时反号；本例以上述实跑方向展示。引用这些数值时不要假定其他输入会产生相同权重。

外面的 DataFrame 将数组装成 `dim_red_t`，默认行号0～3，列名0，形状4×1。包装成表不会重新计算数字。

| 行号 | 0 |
|---|---:|
| 0 | -2.251908 |
| 1 | -1.648833 |
| 2 | 2.748055 |
| 3 | 1.152685 |

每行仍然对应原来那篇文章。新列叫主成分，综合了原来两列的信息，不能直接称为 football 的词频。

`pca` 此时是已经学习好的工具，记录列平均值、组合权重等；`dim_red_t` 是转换出的数据表，两个变量不是同一种对象。

`pca.explained_variance_ratio_` 本次包含约 `[0.939168]`，sum 求和得到浮点数 `exp_var≈0.939168`。print 将它显示到屏幕，表示保留约93.92%的原始总方差，不是分类准确率；表格不变。

`write_pickle(pca, 'pca', o_p)` 将学好的工具存为 `pca.pkl`。`return dim_red_t` 把表交给外面的 `x_pca`；返回不会再做一次降维。

## 4. 配套保存函数

```python
def write_pickle(o_in, n_in, p_in):
    import pickle
    with open(p_in + n_in + '.pkl', 'wb') as file:
        pickle.dump(o_in, file)
```

参数 `o_in` 接要保存的对象；`n_in` 接名称字符串；`p_in` 接末尾带 `/` 的已有目录字符串。import 取来保存工具；`p_in + n_in + '.pkl'` 拼出路径；`wb` 表示按二进制写入；`file` 是 with 管理的文件对象；`dump` 把 `o_in` 写入它。离开 with 后关闭文件。函数没有显式 return，返回 None；保存的对象内容不因此改变。

## 5. 把外面的调用连起来

```python
x_data = xform_fun(df, 'body_sw', 'tf', 1, 1, OUT)
x_chi, selector = chi_fun(
    x_data, df['label'], len(x_data.columns), OUT, 'chi', 0.05
)
x_pca = pca_fun(x_chi, 1, OUT)
```

沿第0篇文章追踪：

```text
football football football today
               │ 数词频
               ▼
           [3, 0, 1]
               │ 按卡方结果保留原列
               ▼
             [3, 0]
               │ PCA减列平均值
               ▼
          [1.75, -1.50]
               │ 使用学到的权重组合
               ▼
           [-2.251908]
```

文章顺序始终对应；改变的是描述文章的数字与特征数量。文本表4×2的两列是“文本、类别”；向量化后4×3的三列是词特征，因此不能只看列数而忽略每列代表什么。
