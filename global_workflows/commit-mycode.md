---
description: 提交代码
---

在提交代码前，按以下步骤执行：

1. 执行 `uv run python -m pytest` 运行所有测试，若失败则停止并报告错误
2. 检查本次修改的文件，确认代码注释均为中文
3. 用中文生成本次改动摘要（改了什么、为什么改）
4. 更新 task.md，将已完成的任务状态改为"✅ 已完成"
5. 执行 git add .
6. 根据改动摘要自动生成符合 Conventional Commits 规范的中文 commit message
7. 执行 git commit，完成提交
8. 询问用户是否需要 git push
