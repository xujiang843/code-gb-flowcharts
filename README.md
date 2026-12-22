# 代码国标流程图 Skill

根据用户上传的 C、C++、Java、Python 等源代码，自动识别程序入口、控制流和核心函数，并按照 GB/T 1526-1989（等同 ISO 5807:1985）的语义生成 Mermaid 流程图。

## 功能

- 自动识别主程序入口
- 提取循环、条件分支、函数调用、输入输出和资源释放
- 生成主程序流程图
- 生成核心函数级流程图
- 使用 Mermaid 近似表达国标流程图符号
- 对每张图执行开始、结束、判断出口和循环回边检查
- 在所有流程图之后附上符号对照表

## 文件结构

```text
code-gb-flowcharts/
├── SKILL.md
├── CLAUDE.md
├── AGENTS.md
├── prompts/
│   └── code-gb-flowcharts.md
└── agents/
    └── openai.yaml
```

## 使用方式

将此 Skill 放入 Codex 的技能目录：

```text
~/.codex/skills/code-gb-flowcharts/
```

Windows 用户通常使用：

```text
C:\Users\你的用户名\.codex\skills\code-gb-flowcharts\
```

上传一个或多个源代码文件后，直接要求生成流程图即可。Skill 会按照文件上传顺序逐个处理，不需要预先提供入口函数名或函数清单。其他 Agent 可以读取 `prompts/code-gb-flowcharts.md`，Claude Code 和支持 `AGENTS.md` 的 Agent 可通过项目入口文件自动加载对应规则。

## 输出内容

每个文件会依次输出：

1. 文件结构摘要
2. 主程序流程图
3. 核心函数流程图
4. 图前自检结论

所有文件处理完成后，会统一输出 Mermaid 形状与 GB/T 1526-1989 符号的对照表，并说明 Mermaid 与国标精确外观之间的差异。

## Mermaid 形状映射

| Mermaid 写法 | 语义 | 国标对应含义 |
| --- | --- | --- |
| `start([开始])` | 开始或结束 | 终端符号 |
| `step[处理]` | 普通操作 | 处理符号 |
| `check{条件}` | 条件判断 | 判断符号 |
| `io[/输入输出/]` | 读写或打印 | 输入输出符号 |
| `call[[函数调用]]` | 子程序调用 | 预定义处理符号 |
| `connA((A))` | 跳转连接 | 连接符 |

Mermaid 只能近似表达国标符号的外观。流程图中的控制流、判断条件和符号语义会按照源代码实际内容生成。

## 适用范围

本 Skill 适合课程报告、程序设计文档、代码结构说明和算法流程分析。它只依据上传代码绘图，不会臆造源代码中不存在的函数、分支或循环。
