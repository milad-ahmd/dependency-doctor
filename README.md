> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/dependency-doctor)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/dependency-doctor/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🩺 dependency-doctor

**Audit vulnerable, outdated and unused packages with a safe upgrade plan. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/dependency-doctor)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/dependency-doctor?style=social)](https://github.com/milad-ahmd/dependency-doctor)
![Category](https://img.shields.io/badge/category-Security%20%26%20Maintenance-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/dependency-doctor/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- dependency-doctor
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/dependency-doctor /tmp/dependency-doctor
mkdir -p ~/.claude/skills && cp -r /tmp/dependency-doctor/skills/dependency-doctor ~/.claude/skills/
```

**Per project:** copy `skills/dependency-doctor` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/dependency-doctor/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Check my dependencies
Plan the upgrade to React 19
```

The full workflow, rules and output format are in [`SKILL.md`](skills/dependency-doctor/SKILL.md).

## 🔎 Sample output

`dep_audit.py` is plain Python 3 with no dependencies, only reads files and never calls a registry. Real output on a small demo Express API:

```text
$ python3 dep_audit.py

Dependency audit: deps-demo  (offline: manifests, imports and lockfiles; no registry lookups)
Manifests: package.json (6)
Lockfiles: none
Scanned: 3 JS/TS, 0 Python, 0 Go files

Findings: 5 (high/medium)
  undeclared         high   npm    uuid: imported but not declared in package.json or a parent package.json <- src/server.js
  unused             high   npm    moment: prod in package.json; no import, script or config reference found
  dev-in-runtime     medium npm    dotenv: devDependency imported from app code; move it to dependencies <- src/server.js
  unlocked           medium npm    package.json: 6 version ranges and no lockfile (express, lodash, moment, jest, dotenv, faker)
  unused             medium npm    jest: dev in package.json; no import, script or config reference found

Needs network, run yourself: npm outdated · npm audit --json
```

Packages used only from scripts or config files are listed separately and never called unused (here `faker`, used by a seed script, is not flagged). The agent then runs `npm audit`, `pip-audit` or `govulncheck` itself for known vulnerabilities and proposes one change at a time.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
