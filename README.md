# 自然中文表达 · natural-chinese-writing

用于中文深度改写和回复校对的可复用 skill。完整收录用户原始提示词，并将它落实为事实保留、信息密度、句子节奏和交付校对规则。

支持两种用法：改写已有文本；直接以自然、准确、简洁的中文回答。不会为了“去 AI 味”编造细节、改变观点，或故意制造语病。无需 API 密钥、第三方依赖或联网；不保证任何 AI 检测结果。

## 安装到 Codex

在终端运行以下命令。已有同名目录时会停止，避免覆盖本地修改。

```sh
(
  set -eu
  skill_source_dir="$(mktemp -d)"
  trap 'rm -rf "$skill_source_dir"' EXIT
  git clone --depth 1 https://github.com/ryanfeng2001/natural-chinese-writing.git "$skill_source_dir/repo"
  skill_parent_dir="${CODEX_HOME:-$HOME/.codex}/skills"
  mkdir -p "$skill_parent_dir"
  if [ -e "$skill_parent_dir/natural-chinese-writing" ] || [ -L "$skill_parent_dir/natural-chinese-writing" ]; then
    echo '同名 skill 已存在；请先检查本地版本。' >&2
    exit 1
  fi
  cp -R "$skill_source_dir/repo/skills/natural-chinese-writing" "$skill_parent_dir/"
)
```

安装后新建会话；如果未发现技能，重启客户端。也可手动把 `skills/natural-chinese-writing` 文件夹复制到 `~/.codex/skills/`。其他支持 `SKILL.md` 的工具按其技能目录约定放置，发现机制以对应工具为准。

## 使用

```text
请用 $natural-chinese-writing 改写下面的文字，保留事实和观点，直接输出全文：
[粘贴原文]
```

```text
本次对话请按 $natural-chinese-writing 的标准回复：先给答案，保留必要依据和不确定性，避免套话和模板化总结。
```

技能允许自动发现，但安装并不意味着所有工具、所有会话都会自动使用。需要稳定启用时，在新会话明确调用；是否设为全局偏好由使用者决定。

## 文件

- [SKILL.md](skills/natural-chinese-writing/SKILL.md)：完整原始提示词、执行规则与交付检查。
- [agents/openai.yaml](skills/natural-chinese-writing/agents/openai.yaml)：Codex 显示名称与调用提示。

本仓库不包含聊天记录、账号信息或设备配置。
