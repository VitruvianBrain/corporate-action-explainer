# Install

[← back to README](../README.md)

## One command

```bash
npx skills add VitruvianBrain/corporate-action-explainer
```

Useful flags: `-g` (global), `-a claude-code -a cursor`, `--copy`, `--list`.

> **Private repo:** until public, the machine needs access to clone `VitruvianBrain/corporate-action-explainer`. Use the local script if you already have the clone.

## Local install

```bash
git clone https://github.com/VitruvianBrain/corporate-action-explainer.git
cd corporate-action-explainer
bash tools/install-skill.sh
```

Copies `skills/corporate-action-explainer/` → `~/.claude/skills/corporate-action-explainer/`. Override with `SKILLS_DIR=...`.

## Claude.ai

Zip the `skills/corporate-action-explainer` folder → Settings → Capabilities → Skills → upload.

## Codex

```bash
npx skills add VitruvianBrain/corporate-action-explainer -a codex -g
```

Keep the YAML `description` on one line (≤600 chars).

## Manual

```bash
mkdir -p ~/.claude/skills/corporate-action-explainer
cp skills/corporate-action-explainer/SKILL.md ~/.claude/skills/corporate-action-explainer/SKILL.md
```
