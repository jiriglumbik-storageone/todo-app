# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A simple to-do list (add, check off, delete) in a single file, `index.html`. HTML, CSS and JavaScript all stay inline in that one file. This is a deliberate constraint: do not split it into separate files or add a build step, framework or dependencies. The UI text is in Czech.

## Running

There is no build, lint or test tooling. Open `index.html` directly in a browser.

## Architecture

- **State:** a single `todos` array of `{ id, text, done, person }`, where `id` is `Date.now()` and `person` is one of the names in the `PEOPLE` constant (Ferda, Jarda, Mirek), or empty/missing for unassigned todos saved before this field existed. It is persisted to `localStorage` under the key `todos`. Reads and writes are wrapped in try/catch so the app still works when storage is unavailable.
- **Update flow:** each mutation (`add`, `toggle`, `remove`) changes `todos`, then calls `save()`, then calls `render()`. `render()` rebuilds the whole list from scratch and updates the empty-state message and the "Zbývá: X z Y" counter. Follow the same pattern for new actions.
- Todo text is inserted with `textContent`, never `innerHTML`, to avoid XSS.
