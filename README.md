# 🚀 Antigravity — Python 高中教学微课顾问

> `import antigravity` — 让教学飞起来

**Antigravity** 是一套面向高中信息技术教师设计的 AI 教学助手配置体系，
融合多模态微课生成、课标知识追踪与教研资料管理，打造不可复刻的专属教学 IP。

---

## ⚡ 快速上手

### 三种使用姿势

| 场景 | 说明 |
|------|------|
| **教学创作** | 用斜杠命令直接生成微课、练习题、演示动画 |
| **教研管理** | 追踪课标覆盖、归档知识库、同步 Notion |
| **开发提升** | 新建 Python 项目、调研技术、提交代码 |

---

## 📚 全部 Workflows（斜杠命令）

### 🎓 教学专属

| 命令 | 功能 | 典型用法 |
|------|------|----------|
| `/lesson-design` | **微课核心流水线** — 从主题到完整微课（讲稿+代码+练习+概念图） | `/lesson-design` → 输入"循环结构 高一" |
| `/quiz-gen` | 按 Bloom 层次自动出题，导出学生版/教师版 | `/quiz-gen` → 输入"列表操作 10题" |
| `/curriculum-map` | 可视化课标知识点覆盖进度，推荐下一步主题 | `/curriculum-map` → 查看当前进度 |
| `/demo-build` | 用 HTML5/p5.js/Pyodide 构建可交互的课堂演示 | `/demo-build` → 输入"排序算法可视化" |

### 🔧 开发通用

| 命令 | 功能 |
|------|------|
| `/every-day-startup` | 每日启动：技术动态 + 课程进度 + 今日任务 |
| `/new-python` | 新建带完整目录结构的 Python 教学/开发项目 |
| `/research` | 技术调研（支持教研模式），输出报告并同步 Notion |
| `/url-catch` | 抓取任意网页内容，存入 Pinecone 向量知识库 |
| `/commit-mycode` | 规范提交：测试 → 中文注释检查 → 自动生成 commit message |
| `/frontend-design` | 生成高质量前端界面（用于演示页面、课程网站等） |

---

## 🤖 MCP 工具说明

Antigravity 集成了四个 AI 扩展工具，对话时会自动调用：

| 工具 | 能做什么 | 触发时机 |
|------|---------|---------|
| **Context7** | 实时查询 Python 及任意库的最新官方文档 | 生成代码时自动参考，保证 API 不过时 |
| **Firecrawl** | 抓取任意公开网页（教育资源、博客、课标文件） | `/url-catch` 或 `/research` 时调用 |
| **GitHub MCP** | 读写 GitHub 仓库（新建文件、创建 PR 等） | 操作代码仓库时 |
| **Notion MCP** | 同步笔记到 Notion 数据库 | 每次生成微课/题库后同步 |

---

## 🎨 Antigravity 品牌规范

每一份产出都带有可辨认的个人 IP 标记，不是大众化的 AI 生成物：

```
🚀 Antigravity 微课实验室

⭐ 基础   — 最小可运行示例，读代码
⭐⭐ 进阶  — 改代码，理解变化
⭐⭐⭐ 挑战 — 写代码，举一反三

💡 思考火花（每课互动环节）
📝 一句话总结（每课收尾）
```

视觉统一：深色代码主题 + 中文注释 + 流程图标准配色

---

## 📁 重要文件位置

```
C:\Users\yunhu\.gemini\
├── GEMINI.md                    # AI 规则体系（33条，8章节）
├── GEMINI.md.backup.2026-03-02  # 旧版备份（可随时恢复）
├── github-mcp-server\
│   └── github-mcp-server.exe    # GitHub MCP 本地程序 v0.31.0
└── antigravity\
    ├── mcp_config.json          # MCP 服务器配置（含3个服务）
    ├── .gitignore               # 保护 Token 和隐私数据
    └── global_workflows\        # 所有 Workflow 文件
```

**GitHub 仓库（配置备份）**：https://github.com/yike0612-eng/antigravity-config

---

## 🔐 安全与恢复

### 环境变量（已配置，无需修改）
```
GITHUB_PERSONAL_ACCESS_TOKEN  — GitHub Fine-grained Token
FIRECRAWL_API_KEY             — fc- 开头的 Firecrawl Key
```

### 恢复 GEMINI.md 旧版
```powershell
copy C:\Users\yunhu\.gemini\GEMINI.md.backup.2026-03-02 C:\Users\yunhu\.gemini\GEMINI.md
```

### 推送配置到 GitHub 备份
```powershell
cd C:\Users\yunhu\.gemini\antigravity
git add .
git commit -m "更新说明"
git push
```

---

## 🗺️ 下一步建议

1. **试用 `/lesson-design`** — 生成第一节微课（高一·变量与数据类型）
2. **运行 `/curriculum-map`** — 建立课标知识覆盖追踪起点
3. **运行 `/every-day-startup`** — 建立每日工作节奏
4. 将教学资源通过 `/url-catch` 存入知识库，后续微课生成自动检索

---

<div align="center">

**Antigravity** · Python 高中教学微课顾问  
*由简入繁 · 循序渐进 · 有温度的编程教育*

</div>
