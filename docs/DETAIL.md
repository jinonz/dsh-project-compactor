# 项目文件收纳

项目会话启动后，将项目根目录中常见的 DSH 上下文和项目元数据文件整理到 `.dsh` 文件夹，例如 `AGENTS.md`、`CLAUDE.md`、`README.md`、`package.json`、锁文件和 `tsconfig.json`。

## 行为

- 创建 `.dsh/README.md` 作为收纳目录说明（仅在文件不存在时）。
- 默认保留 `.git`、依赖目录和构建目录，不遍历子目录。
- 目标同名文件已存在时默认跳过，不覆盖。
- 使用 DSH 文件系统服务提供的原子移动操作；不复制、不删除目标文件。
- 只处理会话工作目录的顶层文件，不会改动源代码目录中的文件。

## 配置

- `directoryName`：收纳目录名，默认 `.dsh`。
- `preserveExisting`：默认 `true`，目标有同名文件时保留源文件并跳过。
- `include`：需要收纳的文件名列表。
- `exclude`：排除名称列表。

## 从 GitHub 安装

把此文件夹内的插件内容提交到 GitHub 仓库根目录。在另一台装有 DSH 的电脑上，用插件管理器添加 Git URL：

```text
https://github.com/YOUR_GITHUB_NAME/dsh-project-compactor.git
```

若用 DSH CLI，可运行：

```powershell
dsh plugin add https://github.com/YOUR_GITHUB_NAME/dsh-project-compactor.git
```

把 `YOUR_GITHUB_NAME` 换成 GitHub 用户名或组织名。更新插件时建议发布 GitHub Release，并在插件管理器更新到对应提交/版本。

若想让工具继续从原路径找到说明文件，可在 `.dsh` 中保留/创建一份入口文件，或根据项目工具支持的方式添加指向 `.dsh` 的链接。文件移动不会自动修改项目构建配置或 Git 忽略规则。
