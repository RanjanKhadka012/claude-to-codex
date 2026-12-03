# Compatibility guide

Use the actual tools and skill format available in the destination Codex environment. Equivalent behavior matters more than matching names.

| Source construct | Adaptation |
| --- | --- |
| `SKILL.md` with `name` and `description` | Usually reusable; validate naming and describe concrete activation conditions. |
| Claude-only metadata such as `context`, `agent`, `model`, `hooks`, or argument hints | Remove from active Codex frontmatter unless the target schema explicitly supports it. Preserve meaningful semantics in the workflow or report what requires configuration. |
| `allowed-tools` | Check target support and identifiers. A list of Claude tools does not grant Codex tools or permissions. |
| `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash` | Describe the operation using available file/search/edit/shell capabilities. Prefer plain operational instructions over fragile exact tool names. |
| `Task`, `Agent`, named Claude subagents | Map to actual available delegation only when authorized and useful. Supply an inline fallback for sequential work when it preserves the workflow. Do not hardcode an unavailable model. |
| `AskUserQuestion` | Use the target environment's user-input tool or ordinary chat. Preserve questions necessary to complete the task. |
| `/some-skill`, `Skill(...)`, or a Claude slash command | Check whether it is a skill, command, or plugin feature. Use `$skill-name` only for an installed Codex skill; convert necessary dependencies or explain the missing capability. |
| `.claude/skills`, `.claude/plugins`, `CLAUDE_PLUGIN_ROOT` | Use skill-relative resource paths and the destination's supported install location. Avoid adding a user's absolute home directory to portable instructions. |
| `CLAUDE.md` instructions | Preserve relevant project conventions through the target's existing instruction system. Do not automatically overwrite or create `AGENTS.md`. |
| MCP server/tool reference | Verify a matching connected capability exists. A skill file does not install a server, establish credentials, or create a connection. |
| Claude plugin hooks, commands, settings | Port only the requested skill and required resources. Explain automatic behaviors that cannot be reproduced by a skill alone. |
| Bash commands and Unix paths | Check shell and installed runtimes. Adapt for PowerShell or use an already available compatible interpreter; do not assume WSL. |
| Scripts, templates, licenses, images | Preserve files actually needed, retaining attribution and license notices. Update relative links after relocation. |

## Preserve the distinction between instructions and software

A skill teaches an agent a workflow. It cannot add an unavailable tool or make a nonexistent platform feature work. If a skill's core depends on a Claude-only service, a full conversion may need a replacement integration; explain that specific dependency rather than claiming an automatic conversion succeeded.

Avoid broad string replacement. For example, `Bash` may occur in a discussion of shell compatibility, and a `.claude` path may document upstream provenance. Review matches individually.

## Provenance note contents

Record the source repository URL, skill subpath, resolved commit or unresolved revision, source license and notice locations, local conversion date, meaningful changes, and remaining limitations. Preserve verbatim legal notices in their original files. If shared scripts or assets came from elsewhere in the repository, identify their source paths too.

On a later update, compare the pinned upstream revision with the requested new revision and preserve intentional local edits. The request to update one skill does not authorize replacing unrelated skill folders.
