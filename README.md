# firefly 竞品情报报告站点

静态 HTML 报告站点，入口 `index.html`，历史报告放在 `reports/`。

## 本地预览

```bash
cd firefly-report-site
python3 -m http.server 8000
# 打开 http://localhost:8000/
```

## 发布前必须确认

- 本报告含竞品情报，默认按“内部资料”处理。
- **GitHub Pages 在个人账号/免费组织下是公开站点**，即使仓库设为私有，Pages 也可能公开；私有 Pages 需要 GitHub Enterprise Cloud。
- 不要在未获批准的情况下把内部竞品情报发布到公网。
- 推荐使用：公司 GitHub Enterprise 私有 Pages、公司 GitLab Pages、公司内部静态托管或飞书云文档。

## 如果使用公司 GitHub Enterprise（私有 Pages）

```bash
cd firefly-report-site
git init
git add .
git commit -m "Add firefly competitive intelligence report 2026-12-07"
# 使用公司仓库地址
git remote add origin git@github.example.com:<org>/firefly-report.git
git push -u origin main
```

然后在仓库 Settings → Pages 中选择分支与目录（root）。具体以公司 GitHub 的私有 Pages 配置为准。

## 如果使用公司 GitLab Pages

把 `firefly-report-site/` 内容放到 GitLab 仓库根目录，添加 `.gitlab-ci.yml` 的 `pages` job，或按公司现有 Pages 模板配置。

## 目录

```
firefly-report-site/
├── index.html                              # 报告入口（归档列表）
├── firefly-competitive-2026-12-07.html     # 根目录报告，URL 形式贴近模板
├── reports/index.html                      # 往期报告归档（按时间倒序）
├── reports/2026-12-07.html                 # 归档副本
├── robots.txt                              # 禁止搜索引擎索引
├── .nojekyll                               # 关闭 GitHub Pages 的 Jekyll 处理
└── README.md
```

## 内部预览（noam tunnel）

```bash
noam tunnel html save . --id firefly-report --title "firefly 竞品情报" -f
noam tunnel html share firefly-report --ttl 2h
```

`share` 输出的 `/s/...` 链接需要飞书登录，适合公司内部；`/t/...` 链接是临时公开预览，谨慎转发。

## 更新下一期

1. 把新报告的单文件 HTML 放到 `reports/YYYY-MM-DD.html`。
2. 在 `index.html` 增加一张卡片链接。
3. 重新提交并发布。
