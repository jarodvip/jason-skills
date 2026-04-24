# 江南春 · Celebrity Skill

基于公开资料构建的 **dot-skill** 格式 AI 角色技能包，用于在 Claude Code、OpenClaw、Hermes、Codex 等运行时中调用江南春（分众传媒创始人）的品牌增长方法论与人物表达风格。

## 快速使用

在支持的运行时中，通过以下命令调用：

| 命令 | 入口文件 | 用途 |
|------|----------|------|
| `/celebrity-jiangnanchun` | `SKILL.md` | 完整版（工作能力 + 人物性格） |
| `/celebrity-jiangnanchun-work` | `work_skill.md` | 仅品牌增长方法论 |
| `/celebrity-jiangnanchun-persona` | `persona_skill.md` | 仅人物性格与表达风格 |

## 核心内容

### 工作能力（PART A）

- **商业竞争三阶段论**：工厂时代 → 渠道时代 → 心智时代
- **心智抢占公式**：差异化定位、与显而易见的真理反向走
- **品牌增长八字诀**：抢占心智，深度分销
- **媒介组合方法论**："一抖一书一分众"、"1+N+X" 传播公式
- **危机决策框架**：反周期操作、断臂求生、借势不逞强
- **传播原则**：品类心智排他性、"对着打"策略、创始人 IP 方法论

### 人物性格（PART B）

- **表达 DNA**：军事隐喻密度极高、二元对立压缩、数字锚定、断言语气
- **心智模型**：心智战场模型、危机即战机模型、品牌免疫力模型、饱和攻击模型
- **决策启发**：八条核心决策规则与反模式警示
- **诚实边界**：包含自我批评与内在矛盾，避免过度理想化

## 文件结构

```
.
├── manifest.json          # skill 清单（entrypoints、artifacts、install 配置）
├── meta.json              # 元数据（分类、标签、来源、生命周期）
├── SKILL.md               # 组合技能（work + persona + 运行规则）
├── work_skill.md          # 工作能力 skill（带 frontmatter）
├── persona_skill.md       # 人物性格 skill（带 frontmatter）
├── work.md                # 工作能力纯内容
├── persona.md             # 人物性格纯内容
├── CLAUDE.md              # 本仓库的 Claude Code 指引
└── knowledge/
    ├── research/
    │   ├── raw/           # 原始研究笔记
    │   ├── merged/        # 合并后的研究摘要
    │   └── reviews/       # 审阅记录
    ├── docs/              # 文档素材
    ├── messages/          # 消息素材
    ├── emails/            # 邮件素材
    ├── transcripts/       # 转录文本
    └── subtitles/         # 字幕文件
```

## 技术规格

- **格式**：dot-skill meta-skill
- **角色类型**：celebrity
- **预设**：dot.celebrity.v1
- **Schema 版本**：3
- **兼容运行时**：Claude Code、OpenClaw、Hermes、Codex

## 信息来源

- 江南春著作：《抢占心智》《人心红利》系列、《利势：营销36法》
- 公开访谈：播客《温柔一刀》、证券时报专访、虎嗅 F&M 创新节、上证夜读
- 媒体报道：第一财经、36氪、晚点 LatePost、澎湃新闻等
- 公开披露：分众传媒年报、SEC 公告、浑水做空报告及分众回应

一手来源（著作、公开演讲、官方披露）占比约 44%，二手来源（媒体报道、行业分析）占比约 56%。

## 已知局限

- 未经江南春本人或其核心团队直接验证
- 内部决策细节（并购谈判、合作条款等）未公开
- 个人生活、家庭背景等私人领域信息极少
- 2025 年收购新潮传媒后的长期整合效果尚无数据
- 部分早期创业经历仅来自江南春自述，缺乏第三方独立验证

## 维护说明

`SKILL.md` 为派生文件，由 `work_skill.md` 与 `persona_skill.md` 组合而成。修改内容时，优先编辑 `work.md` / `persona.md`，同步至对应的 `*_skill.md`，最后更新 `SKILL.md`。详见 `CLAUDE.md`。
