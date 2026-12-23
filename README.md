# DSH 项目文件收纳

一个 DeepSeek Harness（DSH）插件：在项目会话启动时，将项目根目录中常见的上下文和元数据文件收纳到隐藏的 `.dsh` 文件夹中，减少桌面端项目文件列表中的散乱文件。

## 功能

- 自动处理项目根目录的顶层文件。
- 默认收纳 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md`、`README.md`、`package.json`、锁文件和常见配置文件。
- 自动创建 `.dsh/README.md` 作为收纳目录说明。
- `.git`、`node_modules`、`dist`、`build`、虚拟环境等目录不会被遍历。
- 目标目录中已有同名文件时默认跳过，不覆盖原文件。
- 使用 DSH 文件系统服务的原子移动操作。
- 不创建符号链接，也不会修改 Git 忽略规则或项目构建配置。

## 安装

在 DSH 桌面端的插件管理器中添加 GitHub 仓库：

```text
https://github.com/jinonz/dsh-project-compactor.git
```

也可以使用 DSH CLI：

```powershell
dsh plugin --profile desktop add https://github.com/jinonz/dsh-project-compactor.git
```

安装后新建或重新打开一个项目会话，插件会在会话工作目录中执行。

## 配置

插件默认配置位于 `cordis.patch.yml`：

```yaml
- insert:
    - id: dsh-project-compactor
      name: '@jinonz/dsh-project-compactor'
      config:
        directoryName: .dsh
        preserveExisting: true
```

可配置字段：

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `directoryName` | `.dsh` | 收纳目录名称 |
| `preserveExisting` | `true` | 目标中已有同名文件时保留源文件并跳过 |
| `include` | 内置文件列表 | 需要收纳的顶层文件名列表 |
| `exclude` | 常见依赖/构建目录 | 排除名称列表 |

## 注意事项

插件执行的是移动操作。收纳后，原来位于项目根目录的文件会出现在 `.dsh/` 中；如果某个外部工具只会在根目录查找这些文件，它可能无法继续读取原路径。建议先在测试项目中验证，再用于重要项目。

插件只处理项目根目录的顶层文件，不会递归移动源码目录中的文件。

## 从源码安装

```powershell
dsh plugin --profile desktop add "file:E:\downloads\dsh-project-compactor"
```

修改源码后，需要重新执行安装命令或在插件管理器中重新安装 Git 版本。

## 许可证

MIT
