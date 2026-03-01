---
description: 数据采集入库
---

将网页数据采集并存入 Pinecone 向量数据库，步骤如下：

1. 询问用户目标网址和采集目的
2. 调用 Firecrawl MCP 爬取目标网页，获取结构化 Markdown 内容
3. 用中文输出采集结果摘要，询问用户确认
4. 将内容按段落切分，调用 Pinecone MCP 的 upsert 工具写入向量数据库
5. 调用 Pinecone query 验证数据已写入成功
6. 在 Notion 中记录本次采集日志（时间、来源URL、入库条数）
7. 用中文输出完整操作报告
