# Claude to Codex

A Codex skill that adapts Claude skills from GitHub into locally installed Codex skills.

Give Codex a repository, skill folder, or `SKILL.md` link. The workflow retrieves the source, inspects its dependencies, adapts Claude-specific instructions, validates the result, and installs it when usable.

This is an agent workflow, not a standalone converter executable. Codex performs the conversion and needs access to the source repository and local filesystem.

## Install

Ask Codex:

```text
Install the skill from https://github.com/RanjanKhadka012/claude-to-codex
```

Alternatively, copy this repository's `SKILL.md` and `references/` directory together into a folder named `claude-to-codex` in your personal Codex skills directory. Use the skill location supported by your Codex environment; the setup in which this was created uses `~/.codex/skills/claude-to-codex`. Refresh skills or start a new chat if needed.

## Use

```text
$claude-to-codex Convert https://github.com/OWNER/REPO/tree/main/skills/SKILL-NAME
```

Replace the example URL with the actual source. You can also specify a destination or ask for converted files without installation.

## What it handles

- GitHub repository, folder, and skill-file links, including explicit revisions.
- Claude tool instructions, metadata, skill commands, paths, and plugin dependencies.
- Windows shell and runtime differences.
- Supporting scripts, shared references, templates, license notices, and attribution.
- Existing skill-name collisions and repositories containing multiple skills.
- Structural validation and a representative workflow exercise before installation.

## Limits

A skill cannot create an unavailable tool or integration. Essential missing dependencies block installation as ready to use. Claude hooks and plugin settings may require manual configuration or a different integration.

Private repositories require authenticated access. Conversion does not grant redistribution rights to upstream content. Preserve and follow each source repository's license.

## Validation status

The initial skill passed the Codex skill-creator format validator, local Markdown link checks, and three independent instruction-based walkthroughs covering ambiguous repository selection, missing dependencies and name collisions, and Windows shared-resource handling. A real upstream GitHub conversion has not yet been tested.

## Files

- [SKILL.md](SKILL.md): conversion workflow.
- [references/compatibility.md](references/compatibility.md): compatibility mappings and provenance guidance.
