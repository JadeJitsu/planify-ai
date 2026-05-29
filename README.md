# Planify — AI-Enhanced Fork

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](http://www.gnu.org/licenses/gpl-3.0)
[![Please do not theme this app](https://stopthemingmy.app/badge.svg)](https://stopthemingmy.app)

A fork of [Planify](https://github.com/alainm23/planify) by Alain M., extended with Claude AI integration and multi-format export capabilities.

> **Note:** This fork adds AI-assisted task management features on top of the upstream Planify codebase. It is not affiliated with or supported by the original Planify project.

---

## What's New in This Fork

### Claude AI Integration

Connects Planify to the [Anthropic Claude API](https://docs.anthropic.com/en/api/getting-started) for AI-powered task management:

| Feature | How to use |
|---------|-----------|
| **Natural language task creation** | Toggle the ✦ button in quick-add, then type naturally — "buy groceries tomorrow at 5pm high priority" |
| **Subtask generation** | Hover over any task → click ✦ → Claude suggests subtasks as a checklist |
| **Smart scheduling** | Sidebar wand button → AI Assistant → "Schedule undated tasks" or "Prioritize tasks" |
| **AI-assisted import** | Menu → Import Tasks… → select an `.md` or `.json` file → Claude maps it to your project structure |

**Configuration:** Open Preferences → Claude AI, enter your [Anthropic API key](https://console.anthropic.com/), and choose your model (Haiku / Sonnet / Opus).

The API key can also be set via the `ANTHROPIC_API_KEY` environment variable (takes precedence over the stored key).

### Export *(coming soon)*

Multi-format export to CSV, ODS, Markdown, and OmniFocus (OPML / TaskPaper / CSV). Design complete — see [`docs/superpowers/specs/2026-05-29-export-design.md`](docs/superpowers/specs/2026-05-29-export-design.md).

---

## Original Planify Features

<div align="center">
  <span align="center"> <img width="128" height="128" class="center" src="data/icons/hicolor/scalable/apps/io.github.alainm23.planify.svg" alt="Planify Icon"></span>
  <h3 align="center">Never worry about forgetting things again</h3>
</div>

- **Clean GNOME interface** — GTK4 + libadwaita, follows GNOME HIG
- **Todoist & Nextcloud sync** — full bidirectional sync
- **Offline mode** — works without internet, syncs when reconnected
- **Recurring tasks, reminders, labels, priorities**
- **Calendar integration**, drag & drop, dark mode
- **Quick search**, attachments, multi-select

---

## Building from Source

### Dependencies

All upstream Planify dependencies plus the following for AI features:

| Package | Version | Purpose |
|---------|---------|---------|
| libsoup-3.0 | ≥ 3.4.4 | HTTP (Claude API calls) — already upstream dep |
| libsecret-1 | ≥ 0.21.4 | Secure API key storage — already upstream dep |
| libarchive | ≥ 3.7 | ODS export ZIP assembly *(new)* |

Full upstream dependency list:

| Package | Version |
|---------|---------|
| meson | ≥ 0.56 |
| valac | ≥ 0.48 |
| gtk4 | ≥ 4.14.4 |
| libadwaita-1 | ≥ 1.5.3 |
| libgee-0.8 | ≥ 0.20.6 |
| json-glib-1.0 | ≥ 1.8.0 |
| sqlite3 | ≥ 3.45.1 |
| libecal-2.0 | ≥ 3.52.4 |
| gxml-0.20 | ≥ 0.21.0 |

### Build

```bash
git clone https://github.com/JadeJitsu/planify-ai.git
cd planify-ai
meson setup build --prefix=/usr
cd build
ninja
sudo ninja install
```

### Run

```bash
io.github.alainm23.planify
```

Set your Claude API key before using AI features:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
io.github.alainm23.planify
```

Or configure it permanently in **Preferences → Claude AI**.

---

## AI Assistance Disclosure

This fork's new features were designed and implemented with AI assistance from Claude Sonnet 4.6 (Anthropic). See [`AI_CHANGES.md`](AI_CHANGES.md) for a full list of AI-assisted files and the methodology used.

All AI-assisted commits are tagged:
```
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

---

## License

GPL v3 — same as upstream Planify. See [LICENSE](LICENSE).

Original Planify © Alain M. — https://github.com/alainm23/planify
