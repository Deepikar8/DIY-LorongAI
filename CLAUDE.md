# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file vanilla HTML/CSS/JS web app for tracking weekly class schedules for a family (2 adults, 1 child). No build step, no dependencies, no server — open `family-schedule.html` directly in a browser.

## Architecture

Everything lives in `family-schedule.html`:

- **State** — a single `state` object `{ names, classes[] }` held in memory and persisted to `localStorage` under the key `familySchedule`.
- **Rendering** — fully imperative: `render()` rebuilds `#schedule-view` innerHTML from scratch on every state change. There is no virtual DOM or templating library.
- **Forms** — one shared form handles both "add" and "edit" modes, toggled via the `editingId` variable (`null` = add mode, numeric id = edit mode).
- **Data model** — each class entry: `{ id, member, name, days[], start, end, recurrence, location }`. `member` is one of `"adult1" | "adult2" | "child"`. `days` is an array of day names (supports multi-day classes). `recurrence` is one of `"weekly" | "biweekly" | "every3" | "monthly"`.

## Key conventions

- All user-generated strings must be passed through `escHtml()` before being written into innerHTML.
- `render()` must not overwrite form state when `editingId !== null` (known bug: the form title is currently reset unconditionally).
- `save()` must be called after every state mutation; `load()` is called once on page init.
- Member colours: adult1 = `#4f46e5` (indigo), adult2 = `#0891b2` (cyan), child = `#059669` (green).
