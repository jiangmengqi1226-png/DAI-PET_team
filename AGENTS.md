# 团队协作约定（AGENTS.md）

本仓库是团队共享资源库，所有成员及其 AI 助手在操作前请先阅读本文件。

## 首次接入
1. 安装 Git 并配置身份：
   - `git config --global user.name "你的名字"`
   - `git config --global user.email "你的邮箱"`
2. 克隆仓库：`git clone https://github.com/jiangmengqi1226-png/DAI-PET_team.git`
3. 进入目录后先运行 `git pull` 拉取最新内容。

## 日常工作流
1. 动手前先 `git pull`，确保基于最新版本修改。
2. 小步提交，提交信息写清楚改了什么，例如 `docs: 补充项目介绍`。
3. 改完执行 `git add .` -> `git commit -m "..."` -> `git push`。
4. 多人同时改同一文件时先沟通或分文件修改；遇到冲突先 `git pull --rebase` 解决，不会处理就把报错原样发给负责人，不要强推。
5. 禁止：`git push --force`、用 `git reset --hard` 覆盖他人提交、把密码/密钥/token 写进仓库。

## 目录约定
- `docs/`：团队文档、笔记
- `README.md`：项目总览
