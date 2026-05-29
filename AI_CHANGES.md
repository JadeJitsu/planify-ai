# AI-Assisted Changes

This file documents all code changes made with AI assistance (Claude Sonnet 4.6 via Claude Code).
All commits from this integration carry `Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>`.

---

## Feature: Claude AI Integration

Design spec: [`docs/superpowers/specs/2026-05-29-claude-ai-integration-design.md`](docs/superpowers/specs/2026-05-29-claude-ai-integration-design.md)
Implementation plan: [`docs/superpowers/plans/2026-05-29-claude-ai-integration.md`](docs/superpowers/plans/2026-05-29-claude-ai-integration.md)

### New files (AI-generated)

| File | Purpose |
|------|---------|
| `core/Services/AI/Claude.vala` | HTTP client for Anthropic API; API key resolution (env var → libsecret); status signal |
| `core/Services/AI/Prompts.vala` | Static prompt template methods for all AI features |
| `core/Services/AI/TaskParser.vala` | Natural-language → Item struct; subtask generation |
| `core/Services/AI/ImportMapper.vala` | File content (MD/JSON) → project/section/task hierarchy; 50KB chunked mapping |
| `core/Services/AI/Scheduler.vala` | Item list → scheduling/prioritisation suggestions with human-readable reasons |
| `src/Widgets/ClaudeStatusBadge.vala` | Three-state (green/amber/red) connection status badge widget |
| `src/Views/AI/AssistantPanel.vala` | `Adw.BottomSheet` AI assistant: Prioritize + Schedule actions with diff preview |
| `src/Dialogs/ImportDialog.vala` | `Adw.Dialog` file import flow: Claude mapping → ambiguity review → import to Store |
| `src/Dialogs/Preferences/Pages/Claude.vala` | Preferences page: API key field, model selector, connection test |
| `test/test-ai-unit.vala` | GLib.Test unit tests for API key resolution and prompt templates |

### Modified files (AI-assisted)

| File | What changed |
|------|-------------|
| `core/meson.build` | Added `core/Services/AI/` files to `core_files`; added libarchive dep stub |
| `src/meson.build` | Added `ClaudeStatusBadge.vala`, `AssistantPanel.vala`, `ImportDialog.vala`, `Claude.vala` prefs page |
| `test/meson.build` | Added `test-ai` executable and `ai-unit` test suite |
| `data/io.github.alainm23.planify.gschema.xml` | Added `claude-model` GSettings key (string, default `claude-sonnet-4-6`) |
| `core/QuickAddCore.vala` | AI parse toggle button, `Ctrl+Shift+Enter` shortcut, `ai_parse_item()` method |
| `src/Layouts/ItemRow.vala` | Hover-revealed sparkle button, subtask popover, `show_subtask_popover()` method |
| `src/Layouts/Sidebar.vala` | Wand button to open AI assistant bottom sheet |
| `src/MainWindow.vala` | `AssistantPanel` integration; "Import Tasks…" and "Export…" menu items |

---

## Feature: Export (planned — see spec)

Design spec: [`docs/superpowers/specs/2026-05-29-export-design.md`](docs/superpowers/specs/2026-05-29-export-design.md)

Status: **Design complete, implementation not started.**

Planned new files:
- `core/Services/Export/ExportService.vala`
- `core/Services/Export/CsvFormatter.vala`
- `core/Services/Export/OdsFormatter.vala`
- `core/Services/Export/MarkdownFormatter.vala`
- `core/Services/Export/OmniOpmlFormatter.vala`
- `core/Services/Export/OmniTaskPaperFormatter.vala`
- `core/Services/Export/OmniCsvFormatter.vala`
- `src/Dialogs/ExportDialog.vala`

---

## AI Tooling

- **Tool:** Claude Code CLI (claude.ai/code)
- **Model:** Claude Sonnet 4.6 (`claude-sonnet-4-6`)
- **Workflow:** Brainstorming → Design spec → Implementation plan → Subagent-driven development with spec + code quality review per task
- **Session date:** 2026-05-29

All AI-generated commits are identifiable via:
```
Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```
