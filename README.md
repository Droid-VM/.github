# Droid-VM 组织资料（`.github` 仓库）

本仓库即 [Droid-VM](https://github.com/Droid-VM) 组织的
[`.github`](https://github.com/Droid-VM/.github) 仓库，用于维护组织首页简介。

## 结构

```
.github/                  # 本仓库（Droid-VM/.github）
├── README.md             # 本说明（不会显示在组织首页）
└── profile/
    ├── README.md         # 组织首页简介（GitHub 会渲染到 github.com/Droid-VM）
    └── logo.png          # 组织头像 / 简介 Logo（沿用 DroidVM 应用图标）
```

> GitHub 约定：组织下名为 `.github` 的公开仓库中，`profile/README.md`
> 会作为组织首页简介展示。改动推送到 `main` 分支即生效。

## 内容口径（截至 2026-12-10）

- 仓库清单、描述、默认分支、fork 来源等均按 `gh repo list Droid-VM` / GitHub API
  实际查询整理；私有仓库不列入简介。
- 分支约定：接入 `droidvm-meta-repo` 构建的组件稳定分支为 `droidvm`；应用本体
  `DroidVM` 例外使用 `master`；Windows GPU 驱动栈用 `wingpu`；Apple 客户机相关仓库用
  `main` / `wip/hackintosh`；上游 fork 保留原分支。
- 应用版本：稳定版 v0.0.6，`dev` 预发布持续更新。
- 文档站点：<https://droid-vm.github.io/>。

## 更新方法

```powershell
gh repo list Droid-VM --limit 200 --json name,description,defaultBranchRef,isArchived,isFork,visibility
```

核对新增 / 归档 / 改名的仓库后，同步更新 `profile/README.md` 中英文两部分的仓库表与
底部链接引用，并修改文末日期。
