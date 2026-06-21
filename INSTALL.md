# 安装 plotrail-intake

`plotrail-intake` 是一个 Codex / Claude Code Skill。仓库根目录不是 Skill 本体，真正需要复制的是里面的 `plotrail-intake/` 文件夹。

## Codex：macOS 或 Linux

```bash
git clone https://github.com/waylean/plotrail-intake.git
mkdir -p ~/.codex/skills
cp -R plotrail-intake/plotrail-intake ~/.codex/skills/plotrail-intake
```

如果 Codex 没有识别，重启 Codex。

## Claude Code：macOS 或 Linux

```bash
git clone https://github.com/waylean/plotrail-intake.git
mkdir -p ~/.claude/skills
cp -R plotrail-intake/plotrail-intake ~/.claude/skills/plotrail-intake
```

## Codex：Windows PowerShell

```powershell
git clone https://github.com/waylean/plotrail-intake.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\plotrail-intake\plotrail-intake" "$env:USERPROFILE\.codex\skills\plotrail-intake"
```

## 快速测试

粘贴一章已有正文，然后输入：

```text
使用 $plotrail-intake。
先诊断这一章。暂时不要续写，也不要重写。
```

如果只是想润色：

```text
使用 $plotrail-intake。
下面是我已经写好的章节，请按 light refinement 处理。
不要改剧情，不要新增设定，重点优化节奏、人物动机、去 AI 味和章末钩子。
```
