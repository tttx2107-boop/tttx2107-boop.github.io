# 个人科研主页 · 发布说明

## 当前状态

- 主页文件：`index.html`（单文件，无外部依赖，可直接双击预览）
- 目标仓库：`tttx2107-boop/tttx2107-boop.github.io`（Public）
- 目标地址：`https://tttx2107-boop.github.io/`
- 创建仓库的 API 调用返回 403（GitHub 应用权限不足），需账号本人在网页建一次空仓库。

## 需要你做的（一步）

1. 打开 https://github.com/new
2. Repository name 填：`tttx2107-boop.github.io`
3. 选 **Public**，勾选 **Add a README file**
4. 点 Create repository，然后回来告诉我一声

建好后我把 `index.html` 和下方 README 推上去，并在仓库设置里把 Pages 源设为 `main / root`。

## 如果不想自己建仓库

备选：在本机登录 `gh`（`gh auth login`），我改用命令行建仓和推送。需要你配合浏览器授权。

## 页面内容来源

- 姓名、职称、学院、ORCID、邮箱、统计数字：学校学者成果库公开页（2026-12-06 截图）
- 论文 DOI：Crossref 按标题比对核验
- 专利公开号与日期：学校学者成果库公开页
- 项目与教育经历：本人申报材料
- 获奖、教学、招生：未核，未发布

## 后续维护

改 `index.html` 后推到仓库 `main` 分支即可，Pages 会自动更新。增删条目时优先改对应 `<section>` 内的 `.item` 块，保持 DOI 链接可点。
