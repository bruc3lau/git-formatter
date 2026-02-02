---
name: git-formatter
description: 当用户要求提交代码或撰写 commit message 时使用。它能确保 commit 符合 Conventional Commits 规范。
---

# Git 提交规范技能

## 任务指令
1. 分析当前暂存区 (staged) 的代码改动。
2. 根据改动类型选择前缀：feat, fix, docs, style, refactor, test, chore。
3. 撰写简洁的描述。
4. 提供最终的 `git commit -m "..."` 命令。

## 示例
- **输入**: 修改了登录逻辑的 bug。
- **输出**: fix: resolve issue with user login timeout