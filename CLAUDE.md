# ko_01 穗乃香预设：构建、禁区与验证

本仓库维护 Koishi/ChatLuna 的「雪城穗乃香」角色预设：把预设源文件与世界书拼接成最终预设，
按日期归档到 `bin/exports/presets/<MM.DD>/穗乃香.yml`。入库的是源文件，生成物不入库。

## 预设体积

最终预设约 800–830 KB。`prompts` 约 12 KB，每条消息都注入；`world_lores` 约 790 KB，
按关键词触发、按需加载，其中 `constant: true` 的条目当前为 0 个，`tokenLimit: 1000`
限制单次关键词注入的量。体积大不等于上下文占用大。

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

脚本按 `__dirname/..` 解析路径，任意工作目录都可以运行；移动或重命名源文件时，同步修改
脚本开头的路径常量。

## 改动流程

修改世界书源文件后，依次执行：

```bash
node src/validate_preset.js
# 编辑 bin/requirements/世界书/光之美少女世界书Koishi版.yml
node src/integrate_preset.js
node src/validate_preset.js
python src/check_activation.py
# 新增对话例子或世界书条目后，按「预设调试」跑对话测试
```

「预设调试」的步骤写在 `bin/reference_docs/prompt-skill-2026-10-23.md`。

`validate_preset.js` 报 0 errors 后才能提交，warning 也要逐条看过。

## 源文件与生成物

| 文件 | 角色 |
| --- | --- |
| `bin/requirements/世界书/光之美少女世界书酒馆版.json` | 只读原文件，任何情况下不修改 |
| `bin/requirements/世界书/光之美少女世界书Koishi版.yml` | 世界书主文件，手动维护 |
| `bin/requirements/世界书/穗乃香_世界书.yml` | 穗乃香专属背景知识，手动维护 |
| `bin/requirements/穗乃香_预设/穗乃香_预设.yml` | 性格、对话、规则，手动维护 |
| `bin/exports/presets/<日期>/穗乃香.yml` | 生成物（gitignore），不手动修改 |

`convert_world_book.js` 是一次性提取工具，重跑会覆盖 Koishi 版里的手动修改；日常只改
Koishi 版 YAML，再重新集成。

## 集成规则

`integrate_preset.js` 做三件事：

- 把 `穗乃香_世界书.yml` 作为 `world_lores` 的第一个 keywords 条目插入，插入时自动缩进，
  并去掉 `#` 注释行与空行。
- 把整个 `world_lores` 块插到 `format_user_prompt:` 之前。
- 写出前把旧 `穗乃香.yml` 备份到生成目录下的 `backup/穗乃香.yml.bak`；写出后校验文件只有
  一个 `world_lores:` 段，且穗乃香条目排在第一位。

## Git

所有修改通过 git 保存，不手动复制 `.bak` / `.manual_bak`。`.gitignore` 已排除
`bin/exports/`、`bin/data/` 的内容、`dev/`、`*.bak`。重大重构前工作区要保持干净；改过
世界书源文件后必须重跑 `integrate_preset.js`。

## YAML 禁区

以下写法会导致 ChatLuna 解析异常、上下文过大或模型不可用：

- 禁止在 YAML 块标量内使用行首 `#` 注释；`content: |-` 后的内容必须缩进。
- 禁止在源 YAML 中使用第 0 列的 `#` 注释。
- 禁止在 `content: |-` 后紧跟非缩进行，包括空行之后的无缩进内容。
- 禁止手动编辑 `bin/exports/presets/<日期>/穗乃香.yml`。

`validate_preset.js` 检查这些项：行首 `#` 注释（致命）、`content:|-` 后的非缩进行（致命）、
`world_lores` 默认配置完整性（致命）、空关键词或空 content（致命）、重复的 `world_lores`
段（致命）、单字关键词（警告）、重复关键词（信息）。

## 世界书规则

- `constant: true` 保持最小集，当前 0 个；需要恢复时只保留最核心的概念定义，目标不超过
  4K 字符。
- `recursiveScan` 保持 `false`。
- 禁止单字关键词，唯一例外是「渚」。
- 禁止用高频日常词作关键词；角色名写全名，避免用 `未来`、`日向`、`小雪`、`blue`、
  `一花`、`向阳`、`真夏`、`珊瑚`、`心音`、`永久` 这类日常词，否则会被误触发。
- 城市、学校、队伍名放在独立的城市摘要条目里（当前 25 个），不分散写在角色条目中。
- 特殊互动写成「自己声优卡 + 声优角色表 + 重要角色单独条目」：角色表覆盖该声优的全部
  角色，关键词取角色名、声优名与作品名；只有重要角色单开条目（七咲逢×絢辻詞、月島雫、
  ウタ…），其余角色只进角色表。
- 特殊互动按类别写回答思路：先写一类互动的回答方法（触发 → 接住 → 翻译 → 落点或禁忌），
  再给 1–2 条例子；不为新出现的名字追加例子。
- 写法按 `ko 01 note`：事实卡用「同学提起时才想起来 / 本来就知道」的口吻，不用百科结构；
  结构化字段只用于次要背景。
- 激活覆盖：每个会被问到的专名都要有关键词，包括声优本人、同作品角色声优、同声优角色、
  作品名与角色名；正文和关键词都要写，只写正文时激活查不到。
- 一个条目只放一类事实：角色表只放映射，重要角色的关系与共演单独写，条目之间不复制同一
  段内容。
- 改过世界书或新增专名后，先运行 `python src/check_activation.py <产物>`，探针文件在
  `bin/reference_docs/activation-probes.json`；全部 OK 后再跑对话测试。

排查用 `node src/audit_world_book.js`，它输出常驻大小、单字关键词、递归风险等指标。

## 注入视角

ChatLuna 命中条目后，把同一次注入的条目用 `\n` 拼接，按 `config.loreBooksPrompt` 渲染成
一条 human 消息。用默认模板时，模型会把设定当成用户刚发来的资料。

- 顶层 `config.loreBooksPrompt` 给内容加上【记忆片段】前缀，声明这些是角色早已掌握的知识；
  不复述内容，也不出现「设定」「资料」「世界书」这类词。
- `### 角色扮演强制规则` 里另写一条对应规则。
- 模板只使用 `{input}` 一个变量；其他 `{`、`}` 会被 LangChain 当作模板变量。
- 模板不用行首 `#` 注释；文字写成「这段内容是什么性质」的说明，不写「你必须……」，避免
  把说明变成指令。

验证：`NODE_PATH=<chatluna 实例的 node_modules> node bin/data/verify-injection.cjs <MM.DD>`，
检查 YAML 解析、条目数、模板变量数与渲染后的消息类型（应为 `HumanMessage`）。这个脚本是
中间产物，验证完成后可以删除这个脚本文件。

## 角色例子

1. 从用户描述里提取性格、行为模式与标志性台词。
2. 放到对应版块：性格 → `### 性格`；说话方式 → `### 核心对话风格`；台词 → `#### 对话示例`；
   角色互动 → `#### 角色互动对话示例`；特殊互动 → `#### 特殊互动对话示例`；行为规则 →
   `### 重要行为规则`。
3. 不复制原始叙述，提取为通用的角色设定。
4. 涉及背景知识时同步修改 `穗乃香_世界书.yml`；特殊互动的现实素材写进 `特殊互动素材` 与
   `特殊互动素材_声优角色表` 两张事实卡（关键词具体、`scanDepth: 1`、不超过 600 字符，
   开头标「特殊互动分类」）；重要角色才单开条目。
5. 新增内容后按「预设调试」跑对话测试，记录到 `dev/dialogues/`；测试模型固定为
   `deepseek/deepseek-flash`。更早创建的 pro 房间先发
   `/chatluna.room.set -m deepseek/deepseek-flash` 并回复 `Y`。
6. 重跑 `node src/integrate_preset.js` 生成最终预设。
7. 世界书内容只改 `光之美少女世界书Koishi版.yml`，不动酒馆版 JSON。

## 文件

脚本：

| 路径 | 内容 |
| --- | --- |
| `src/integrate_preset.js` | 拼接预设与世界书，按日期归档 |
| `src/validate_preset.js` | 格式校验，改过世界书后必须运行 |
| `src/audit_world_book.js` | 输出常驻大小、单字关键词与递归风险 |
| `src/check_activation.py` | 世界书激活自检 |
| `src/prune_world_book.js` | 世界书精简与高危关键词修复（一次性） |
| `src/convert_world_book.js` | 酒馆 JSON 转 Koishi YAML（一次性） |
| `src/extract_disabled_entries.js` | 把酒馆版中的禁用条目迁到 Koishi 版（一次性，已加防重跑保护） |
| `src/fix_context_cost.js` | 关闭 `recursiveScan`、压缩常驻条目、单字关键词改全名（一次性） |
| `src/prune_fanon.js` | 移除作者私设框架（一次性，按关键词精确匹配定位条目） |

数据与文档：

| 路径 | 内容 |
| --- | --- |
| `bin/requirements/预设文档.md` | ChatLuna 预设格式参考 |
| `bin/reference_docs/activation-probes.json` | 激活自检的探针问题 |
| `bin/data/` | 中间产物（gitignore，仅保留 `.gitkeep`） |
| `dev/` | 开发记录（gitignore） |

## 预设格式

顶层键：`keywords`、`prompts`（system 角色，YAML block scalar 内的 Markdown）、
`world_lores`（集成后才有）、`format_user_prompt`，以及可选的 `config`（注入模板）。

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
