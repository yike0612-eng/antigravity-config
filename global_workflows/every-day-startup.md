---
description: 每日启动
---

每天开始工作前执行以下步骤：

1. 用 Firecrawl 抓取以下内容并用中文总结：
   - https://news.ycombinator.com（技术动态）
   - https://www.python.org/dev/（Python 版本动态）
   - 用户指定的竞品或行业网站
2. 读取当前项目的 task.md，列出今日未完成任务
3. 若存在 curriculum_coverage.md，展示微课制作进度概览（已完成/进行中/未覆盖数量）
4. 调用 Notion MCP，在"每日记录"数据库新建今日页面，写入：
   - 今日日期
   - 技术动态摘要
   - 教学进度快报（微课覆盖率）
   - 今日计划任务列表
// turbo
5. 执行 `git status` 查看昨日未提交内容
6. 用中文输出今日工作优先级建议，区分"🎓 教学任务"和"🔧 开发任务"
