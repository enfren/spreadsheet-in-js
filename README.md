# Spreadsheet in JS, no dependencies

A step-by-step tutorial building a working spreadsheet from scratch in a single HTML file — no libraries, no build step, no server.

**[Live Demo →](https://enfren.github.io/spreadsheet-in-js/)**

## Stages

| File | Adds |
|------|------|
| `01-grid.html` | Editable grid, formula bar, Enter-to-move |
| `02-arithmetic.html` | `=A1+B2` style formulas, recalc on blur |
| `03-functions.html` | `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT` |
| `04-logic.html` | `IF`, `COUNTIF`, `ROUND`, `TODAY` |
| `05-io.html` | Copy/paste, CSV export, Clear All |

## How to use

Open any `.html` file directly in a browser. No install, no server.

Each stage is a complete, working spreadsheet. Later stages include everything from earlier ones.

## What you'll learn

- How `contenteditable` turns a `<td>` into an input
- How to store cell data separately from display
- How to parse and evaluate formulas with a dependency-aware recalc loop
- How to handle ranges (`A1:A5`), functions, and conditional logic
- How to wire up clipboard and file I/O in vanilla JS

## No dependencies

Zero `npm install`. Zero `<script src>`. Each file is one HTML document with inline CSS and JS. 
