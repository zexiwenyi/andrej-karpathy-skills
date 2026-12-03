# andrej-karpathy-skills · 中文使用说明

> 一份用于改善 Claude Code 行为的 `CLAUDE.md` 指南，源自 Andrej Karpathy 对大模型编码常见问题的观察，面向使用 Claude Code / Cursor 的开发者。
>
> 来源仓库：https://github.com/zexiwenyi/andrej-karpathy-skills ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-20 ｜ 文件数：14

## 一、这是什么

本项目把 Andrej Karpathy 关于 LLM 编码陷阱的观察浓缩成一个 `CLAUDE.md` 文件，用于约束 Claude Code 等编码 Agent 的行为。针对"擅自假设、过度工程、误改无关代码、缺少可验证目标"四类问题，给出四条可执行原则。仓库同时提供 Cursor 规则文件与示例，便于在 Claude Code、Cursor 或自有项目中复用。本仓库为上游项目的 fork/镜像副本。

## 二、核心机制

原 README 归纳的四大原则如下：

- **Think Before Coding（编码前先思考）**：不要假设、不要隐藏困惑、要摆出权衡。明确陈述假设（不确定就问而不是猜）；有歧义时列出多种解释而非默默选一种；有更简单方案时主动提出；困惑时停下来指明不清楚的地方并请求澄清。对应问题：错误假设、隐藏困惑、缺失权衡。
- **Simplicity First（简单优先）**：只写解决问题的最少代码，不做投机性设计。不加需求之外的功能；不为一次性代码做抽象；不加未被要求的"灵活性/可配置性"；不为不可能发生的场景加错误处理；200 行能写成 50 行就重写。检验标准：资深工程师会说"太复杂"吗？会则简化。对应问题：过度复杂、臃肿抽象。
- **Surgical Changes（外科手术式修改）**：只动必须动的地方，只清理自己制造的混乱。编辑已有代码时，不"顺手改进"相邻代码、注释或格式；不重构没坏的东西；沿用现有风格；发现无关的死代码只提报告、不删除。改动产生孤儿代码时，删除因本次改动而失效的 import/变量/函数；不删原先就存在的死代码（除非被要求）。检验标准：每一行改动都能直接追溯到用户需求。对应问题：越界改动、误碰不该碰的代码。
- **Goal-Driven Execution（目标驱动执行）**：定义成功标准，循环直到验证通过。把命令式任务改写成可验证目标，例如"加校验"→"为非法输入写测试再让它通过"，"修 bug"→"写复现测试再让它通过"，"重构 X"→"确保前后测试都通过"。多步任务先写简短计划，每步标注验证方式。强成功标准让模型自主循环，弱标准（"让它能跑"）需要不断澄清。对应问题：缺乏杠杆与可验证标准。

**关键洞察**（原 README 引用 Andrej）：LLM 非常擅长循环直到达成具体目标——不要告诉它做什么，给出成功标准让它自己跑。

## 三、目录结构

```
andrej-karpathy-skills/
├── .claude-plugin/        # Claude Code 插件市场/插件定义
├── .cursor/               # Cursor 项目规则（karpathy-guidelines.mdc）
├── skills/                # 技能定义
├── CLAUDE.md              # 核心指南文件（四原则）
├── CURSOR.md              # Cursor 规则的安装与使用说明
├── EXAMPLES.md            # 示例
├── README.md              # 原英文说明
└── README.zh.md           # 原仓库自带的简体中文说明
```

## 四、安装与使用

原 README 提供三种方式：

### 方式一：Claude Code 插件（推荐）

在 Claude Code 中先添加市场，再安装插件：

```
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

安装后指南作为插件生效，可在所有项目中使用。

### 方式二：CLAUDE.md（单项目）

新项目直接下载：

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```

已有项目追加：

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md >> CLAUDE.md
```

### 方式三：Cursor 规则（.mdc）

仓库已提交 Cursor 项目规则 `.cursor/rules/karpathy-guidelines.mdc`，在 Cursor 中打开本项目即可生效；在其他项目中使用及与 Claude Code 的关系见 `CURSOR.md`。

### 自定义

指南设计为可与项目特定说明合并，在 `CLAUDE.md` 中追加类似内容：

```markdown
## Project-Specific Guidelines

- Use TypeScript strict mode
- All API endpoints must have tests
- Follow the existing error handling patterns in `src/utils/errors.ts`
```

## 五、注意事项

- **上游关系**：本仓库为 fork/镜像，上游为 `forrestchang/andrej-karpathy-skills`（安装命令中的市场地址即指向该仓库）；内容源自 Andrej Karpathy 的公开观察，遵循上游 MIT License。
- **权衡提示**：指南偏向"谨慎胜过速度"。对琐碎任务（拼写修正、明显的一行改动）请自行判断，不必套用完整流程；目标是减少非平凡工作上的昂贵错误，而非拖慢简单任务。
- **生效判断**：指南生效的表现是 diff 中无关改动更少、因过度复杂导致的重写更少、澄清问题出现在实现之前而非出错之后、PR 干净且无顺手重构。
- **适用范围**：指南针对 Claude Code 的 `CLAUDE.md` 机制设计，Cursor 需使用 `.mdc` 规则文件；其他工具需自行迁移格式。
- **文档完整性**：原 README 约 6 KB，结构清晰（问题、方案、四原则详解、安装、Cursor、自定义、权衡、MIT）；本说明按其原结构提炼，未增加原文之外的新原则。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/andrej-karpathy-skills
- 上游项目：https://github.com/forrestchang/andrej-karpathy-skills
- Karpathy 原始观察：https://x.com/karpathy/status/2015883857489522876
- 作者新项目 Multica：https://github.com/multica-ai/multica
