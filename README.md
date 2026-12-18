<p align="left">
  <img src="assets/icon.svg" alt="trace-code-data icon" width="72" height="72" />
</p>

# 跟着数据读代码 · trace-code-data

面向编程新手的 Agent Skill：用同一份具体小数据，沿真实代码逐行解释注释、参数和变量，展示从调用、中间变换到返回结果的全过程。

## 它怎样讲代码

- 展示当前讨论范围内的真实源码，并解释原代码注释。
- 将外部实参与内部形参逐个对应，说明类型、具体值和用途。
- 逐个解释中间变量、工具对象及其状态变化。
- 在关键步骤展示“代码 → 动作 → 具体数据”，包括内容、形状、索引和列名。
- 拆开长表达式，从内向外展示中间结果。
- 区分打印、保存和返回，追踪外部变量如何接住结果。
- 最后沿一条记录，把整条变化路径串起来。
- 默认先讲解，不强制出题、预测或改写；学习范围和节奏由用户决定。

## 使用示例

在已加载该技能的 Agent 中发送：

```text
请使用 trace-code-data，带我串讲这段代码。
逐行解释注释、参数和变量，
用同一份小数据展示每一步的变化，先不要出题。
```

Codex 中可以显式写：

```text
$trace-code-data 只复习第4天的三个函数，边串代码边展示数据变化。
```

Claude Code 中可以使用：

```text
/trace-code-data 带我从调用、传参一直讲到返回结果。
```

## 安装

将整个仓库放到目标 Agent 会读取的技能目录，文件夹命名为 `trace-code-data`。具体目录和加载方式以该 Agent 的配置为准。

共享技能目录示例：

```bash
git clone https://github.com/fjdaj0419/trace-code-data.git "$HOME/.agents/skills/trace-code-data"
```

Claude Code 个人技能目录示例：

```bash
git clone https://github.com/fjdaj0419/trace-code-data.git "$HOME/.claude/skills/trace-code-data"
```

也可下载仓库 ZIP，解压后将完整文件夹放到对应技能目录。保留 `references/`，教学规则会按需读取其中的示例。已有同名文件夹时，先检查已有内容，再选择更新方式。

## 文件结构

```text
trace-code-data/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── teaching-example.md
```

- [SKILL.md](SKILL.md)：完整教学规则和内部自检清单。
- [agents/openai.yaml](agents/openai.yaml)：显示名称与默认调用提示。
- [references/teaching-example.md](references/teaching-example.md)：词频、卡方筛选和 PCA 的完整教学示例。

## 一个教学片段

```text
football football football today
               │ 统计词频
               ▼
           [3, 0, 1]
               │ 筛选原来的特征列
               ▼
             [3, 0]
               │ PCA 减去列平均值
               ▼
          [1.75, -1.50]
               │ 按学习到的权重组合
               ▼
           [-2.251908]
```

具体数值来自仓库示例的实际计算，仅用于对应的输入和参数。它不会把示例结果当成其他数据的输出，也不会把保留方差比例说成分类准确率。

## 执行边界

讲解不代表授权修改源码、安装依赖或创建练习。运行小示例时优先使用临时输出位置，不覆盖用户的数据或模型。无法运行验证时，应注明手算、推导或示意。
