# CLAUDE.md

本仓库维护 Koishi/ChatLuna 的「雪城穗乃香」角色预设：把预设源文件与世界书拼接成最终预设，按日期归档到 `bin/exports/presets/<MM.DD>/穗乃香.yml`。生成物不入库。

## 文件大小

最终预设约 800–830 KB：`prompts` 约 12 KB，每条消息注入；`world_lores` 约 790 KB，按关键词触发、按需加载。`world_lores` 中 `constant: true` 当前为 0 个；`tokenLimit: 1000` 限制单次关键词注入。文件大不等于上下文爆炸。

## 命令

```bash
node src/integrate_preset.js              # 拼接 → bin/exports/presets/<今天>/穗乃香.yml
node src/integrate_preset.js 07.18        # 指定日期
node src/validate_preset.js               # 校验今天生成的预设
node src/validate_preset.js 07.27         # 校验指定日期
node src/audit_world_book.js              # 常驻大小 / 单字关键词 / 递归 / 连环触发
python src/check_activation.py            # 探针问题 → 命中条目
node src/prune_world_book.js              # 高危关键词修复 + 城市摘要（重大重构用）
node src/convert_world_book.js --force    # 酒馆 JSON → Koishi YAML（会覆盖手动修改）
```

脚本按 `__dirname/..` 解析路径，任意工作目录可运行；移动或重命名源文件时同步改脚本开头的路径常量。

## 强制流程

修改世界书源文件后：

```bash
node src/validate_preset.js
# 编辑 bin/requirements/世界书/光之美少女世界书Koishi版.yml
node src/integrate_preset.js
node src/validate_preset.js
python src/check_activation.py
# 新增对话例子或世界书条目后按「预设调试」跑对话测试
```

`validate_preset.js` 0 errors 后才能 commit；warning 也要逐条看。

## 源文件与生成物

| 文件 | 角色 |
| --- | --- |
| `bin/requirements/世界书/光之美少女世界书酒馆版.json` | 只读原文件，任何情况下不修改 |
| `bin/requirements/世界书/光之美少女世界书Koishi版.yml` | 世界书主文件，手动维护 |
| `bin/requirements/世界书/穗乃香_世界书.yml` | 穗乃香专属背景知识，手动维护 |
| `bin/requirements/穗乃香_预设/穗乃香_预设.yml` | 性格、对话、规则，手动维护 |
| `bin/exports/presets/<日期>/穗乃香.yml` | 生成物，不手改 |

`convert_world_book.js` 是一次性提取工具，重跑会覆盖 Koishi 版手动修改；`extract_disabled_entries.js` 已加防重跑保护。日常只改 Koishi 版 YAML，再重新集成。

## 集成规则

`integrate_preset.js`：

- 把 `穗乃香_世界书.yml` 作为 `world_lores` 第一个 keywords 条目插入；自动缩进，剥离 `#` 注释行与空行。
- 把整个 `world_lores` 块插到 `format_user_prompt:` 之前。
- 写出前把旧 `穗乃香.yml` 备份到 `backup/穗乃香.yml.bak`；写出后校验只有一个 `world_lores:` 段，穗乃香条目在第一位。

## Git

所有修改走 git，不手动复制 `.bak` / `.manual_bak`。`.gitignore` 已排除 `bin/exports/`、`bin/data/` 内容、`dev/`、`*.bak`。重大重构前工作区要干净；改世界书源文件后必须重跑 `integrate_preset.js`。

## YAML 禁区

以下会导致 ChatLuna 解析异常、上下文爆炸或模型不可用：

- 禁止在 YAML 块标量内使用行首 `#` 注释；`content: |-` 后的内容必须缩进。
- 禁止在源 YAML 中使用 column 0 的 `#` 注释。
- 禁止在 `content: |-` 后紧跟非缩进行（包括空行后的无缩进内容）。
- 禁止手动编辑 `bin/exports/presets/<日期>/穗乃香.yml`。

`validate_preset.js` 检查：行首 `#` 注释（致命）、`content:|-` 后非缩进行（致命）、`world_lores` 默认配置完整性（致命）、空关键词/空 content（致命）、重复 `world_lores` 段（致命）、单字关键词（警告）、重复关键词（信息）。

## 世界书规则

- `constant: true` 保持最小集，当前 0 个；如需恢复，只保留最核心概念定义（目标 ≤4K 字符）。
- `recursiveScan` 保持 `false`。
- 禁止单字关键词，唯一例外「渚」。
- 禁止高频日常词作关键词；角色名用全名，避免 `未来`、`日向`、`小雪`、`blue`、`一花`、`向阳`、`真夏`、`珊瑚`、`心音`、`永久` 这类日常词误触发。
- 城市/学校/队伍名放独立城市摘要条目（当前 25 个），不分散在角色条目里。
- 特殊互动用「自己声优卡 + 声优角色表 + 重要角色单独条目」：角色表覆盖所有特殊互动声优的角色（关键词 = 角色名 + 声优名 + 作品名）；只有重要角色单开（七咲逢×絢辻詞、月島雫、ウタ…），其余只进表。
- 特殊互动按类回答：先写每类回答思路（触发 → 接住 → 翻译 → 落点/禁忌），再给 1–2 条例子；不为新名字追加例子。
- 写法按 `ko 01 note`：事实卡用「同学提起时才想起来 / 本来就知道」的口吻，不用百科结构；结构化字段只留给次要背景。
- 激活覆盖：每个会被问到的专名都有关键词——声优本人、同作品角色声优、同声优角色、作品名、角色名；正文和关键词都要写，只写正文时激活会查不到。
- 一个条目只放一类事实；角色表只放映射；重要角色的关系/共演单独写；条目间不复制同一段内容。
- 改世界书或新增专名后先跑 `python src/check_activation.py <产物>`，探针在 `bin/reference_docs/activation-probes.json`；全 OK 再跑对话测试。

排查：`node src/audit_world_book.js` 输出常驻大小、单字关键词、递归风险等指标。

## 注入视角

ChatLuna 命中条目后，把同次注入的条目用 `\n` 拼接，按 `config.loreBooksPrompt` 渲染成一条 human 消息。默认 `{input}` 会让模型把设定当成用户刚发来的资料。

- 顶层 `config.loreBooksPrompt` 给内容套【记忆片段】前缀，声明为角色早已掌握的知识；不复述、不提「设定/资料/世界书」。
- `### 角色扮演强制规则` 加对应规则做双重保险。
- 模板只出现一个变量 `{input}`；其他 `{` / `}` 会被 LangChain 当模板变量。
- 模板不用行首 `#` 注释；写成「这段内容是什么性质」的说明，不写「你必须……」污染指令强度。

验证：`NODE_PATH=<chatluna 实例的 node_modules> node bin/data/verify-injection.cjs <MM.DD>`，检查 YAML 解析、条目数、模板变量数与渲染消息类型（应为 `HumanMessage`）。脚本是中间产物，用完可删。

## 角色例子

1. 从用户描述提取性格、行为模式、标志性台词。
2. 放到对应版块：性格 → `### 性格`；说话方式 → `### 核心对话风格`；台词 → `#### 对话示例`；角色互动 → `#### 角色互动对话示例`；特殊互动 → `#### 特殊互动对话示例`；行为规则 → `### 重要行为规则`。
3. 不复制原始叙述，提取为通用角色设定。
4. 涉及背景知识时同步 `穗乃香_世界书.yml`；特殊互动现实素材写进 `特殊互动素材` / `特殊互动素材_声优角色表` 两张事实卡（关键词具体、`scanDepth: 1`、≤600 字符，开头标 `特殊互动分类`）；重要角色才单开条目。
5. 新增内容后按「预设调试」跑对话测试，记录到 `dev/dialogues/`；测试模型固定 `deepseek/deepseek-flash`。更早创建的 pro 房间先发 `/chatluna.room.set -m deepseek/deepseek-flash` 并回 `Y`。
6. 重跑 `node src/integrate_preset.js` 生成最终预设。
7. 世界书内容只改 `光之美少女世界书Koishi版.yml`，不动酒馆版 JSON。

## 文件

| 路径 | 内容 |
| --- | --- |
| `src/integrate_preset.js` | 拼接预设 + 世界书，按日期归档 |
| `src/validate_preset.js` | 格式校验，改世界书后必须跑 |
| `src/audit_world_book.js` | 常驻大小、单字关键词、递归风险 |
| `src/check_activation.py` | 世界书激活自检 |
| `src/prune_world_book.js` | 世界书精简（一次性） |
| `src/convert_world_book.js` | 酒馆 JSON 转 Koishi YAML（一次性） |
| `bin/requirements/预设文档.md` | ChatLuna 预设格式参考 |
| `bin/requirements/穗乃香_预设/穗乃香_预设.yml` | 预设源文件 |
| `bin/requirements/世界书/穗乃香_世界书.yml` | 穗乃香专属世界书 |
| `bin/requirements/世界书/光之美少女世界书Koishi版.yml` | 其他角色世界书，手动维护 |
| `bin/requirements/世界书/光之美少女世界书酒馆版.json` | 酒馆原文件，只读 |
| `bin/exports/presets/<日期>/穗乃香.yml` | 生成物（gitignore） |
| `bin/data/` | 中间产物（gitignore，仅 `.gitkeep`） |
| `dev/` | 开发记录（gitignore） |

## 预设格式

顶层键：`keywords`、`prompts`（system 角色，YAML block scalar 内的 Markdown）、`world_lores`（集成后才有）、`format_user_prompt`、可选 `config`（注入模板）。

`穗乃香_预设.yml` 的 system prompt 版块：

```
### 角色扮演强制规则
### 基本个人信息
### 性格
### 秘密身份
### 核心对话风格
    #### 对话示例
    #### 角色互动对话示例
    #### 特殊互动对话示例
### 重要行为规则
### 输出格式规则
### 消息拆分与长度
### 表情包
### Character Guidelines
```

格式细节见 `bin/requirements/预设文档.md`。
