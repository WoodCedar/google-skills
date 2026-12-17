# Google Skills

供 Google Antigravity 和 Gemini CLI 使用的中文 Agent Skills。每个技能都有独立目录，可以只装需要的那一个。这是社区项目，由 WoodCedar 维护。

## 技能目录

| 技能 | 适用场景 | 示例请求 |
| --- | --- | --- |
| [skill-release-check](skills/skill-release-check/SKILL.md) | 公开分享技能前，检查遗漏的文件、私人信息和换台电脑后会失效的依赖 | 帮我检查 skills/my-skill 能否公开分发，只列出问题和修复建议。 |

## 安装

### Antigravity 和 Gemini CLI 共用

1. [下载仓库 ZIP](https://github.com/WoodCedar/google-skills/archive/refs/heads/main.zip) 并解压，打开 `skills`，先阅读所需技能的 `SKILL.md`。
2. 把整个 `skill-release-check` 文件夹复制到项目根目录的 `.agents/skills/` 下。目录不存在时先创建。希望所有项目都能使用时，改放到用户主目录的 `~/.agents/skills/` 下。两处选一处即可。
3. 打开项目的新会话。最终路径应以 `.agents/skills/skill-release-check/SKILL.md` 结尾。

在 Antigravity 中输入 `/skill-release-check` 并附上待检查的目录。在 Gemini CLI 中用 `/skills list` 查看技能，再发送上表的示例请求，把路径改成自己的目录。

### 只用 Gemini CLI

也可以在目标项目中执行以下命令。需要安装 Git。确认来源和安装位置后，按终端提示操作。

```sh
gemini skills install https://github.com/WoodCedar/google-skills.git --path skills/skill-release-check --scope workspace
gemini skills list
```

卸载时，在同一项目中运行 `gemini skills uninstall skill-release-check --scope workspace`。手动安装的用户可以把对应技能目录移出 `.agents/skills/`。升级前请备份自己的修改，替换整个技能目录后重新打开会话。

不同版本的加载规则见 [Antigravity 文档](https://antigravity.google/docs/skills/) 和 [Gemini CLI 文档](https://geminicli.com/docs/cli/skills/)。

## 添加技能

在 `skills/<技能名>/SKILL.md` 中填写 YAML 头部的 `name` 和 `description`，正文写明操作步骤和验收方法。名称使用小写英文字母、数字和连字符，与目录名保持一致。把需要的资源放在该目录内，用相对路径引用。

提交前用干净目录试装，检查实际提交的文件，移除凭据、私人数据和机器专属配置。在上表补充用途和一个可以直接试用的请求。

## 许可

[MIT](LICENSE) · Copyright © 2026 WoodCedar
