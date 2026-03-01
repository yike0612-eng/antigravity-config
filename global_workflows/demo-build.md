---
description: 构建 Python 教学互动演示
---

为教学主题构建可交互的 🚀 Antigravity 风格 Web 演示：

1. 询问演示主题（如"排序算法可视化"、"变量内存模型"、"递归调用栈"）
2. 确定技术方案：
   - 简单演示：纯 HTML/CSS/JS（单文件，可直接打开）
   - 复杂动画：p5.js 或 D3.js
   - Python 交互：Pyodide（浏览器端 Python 运行时）
3. 使用 /frontend-design 的美学标准设计界面，但统一 Antigravity 品牌配色：
   - 深色主题背景
   - 代码区域用等宽字体 + 语法高亮
   - 交互控件清晰、适合课堂投屏
4. 代码中添加中文注释，解释每个教学环节的设计意图
// turbo
5. 在浏览器中预览验证
6. 导出为独立可运行的 HTML 文件
7. 保存到 demos/[主题]_[日期]/ 目录，含 README.md 使用说明
