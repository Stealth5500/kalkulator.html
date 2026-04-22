# kalkulator.html

> A static, single-file calculator built with HTML, CSS, and vanilla JavaScript — with no dependencies, no build step, and enough comments to teach a beginner everything that is going on.

![Calculator screenshot](https://github.com/user-attachments/assets/2de0f98c-b54e-4180-889e-a20d43fa4be9)

---

## Table of Contents

1. [About the project](#about-the-project)
2. [How Claude helped build it](#how-claude-helped-build-it)
3. [Features](#features)
4. [Usage](#usage)
5. [Keyboard shortcuts](#keyboard-shortcuts)
6. [Code tour — what makes it "verbose"](#code-tour--what-makes-it-verbose)
7. [File structure](#file-structure)

---

## About the project

`kalkulator.html` is a fully functional calculator that lives in **one HTML file**.  
Open it in any modern browser and it just works — no `npm install`, no server, no framework.

The design intentionally mirrors a classic iOS-style calculator:

| Element | Detail |
|---|---|
| Dark theme | Deep blue-to-navy gradient background |
| Button grid | 4 × 5 CSS Grid layout |
| Operator accent | Orange (`#e8831a`) for `÷ × − +` and `=` |
| Wide zero | `0` spans two columns, just like on a physical device |
| Tall equals | `=` spans two rows |
| Dual display | Expression history line + large current-value line |

---

## How Claude helped build it

This project was built interactively with **Claude** (by Anthropic). Below is a summary of how the conversation progressed from a blank file to a finished calculator.

### 1 · Starting the conversation

The opening prompt was deliberately open-ended:

> *"Help me build a static HTML calculator. I want it to be verbose — every block of code should explain what it is doing and why."*

Claude immediately suggested structuring the file in three clear sections (HTML skeleton → CSS styles → JavaScript logic) and proposed a state-object pattern for the JS so that all mutable data lives in one place rather than scattered across loose global variables.

### 2 · Designing the state model

Before writing a single line of CSS, Claude walked through the minimal set of state properties needed:

```js
const state = {
  currentInput:     "0",   // digits the user is currently typing
  previousInput:    "",    // left-hand operand stored after operator press
  operator:         "",    // pending operator symbol, e.g. "×"
  waitingForSecond: false, // true right after an operator is pressed
  justComputed:     false, // true right after = is pressed
};
```

The explanation Claude gave:

> *"`waitingForSecond` and `justComputed` are two separate flags because their behaviour differs: pressing a digit after an operator starts a new number, but pressing an operator after `=` should chain (use the result as the new left-hand operand)."*

### 3 · Building the CSS Grid layout

Claude suggested `grid-template-columns: repeat(4, 1fr)` for the button area and explained how `grid-column: span 2` and `grid-row: span 2` create the wide `0` button and the tall `=` button without any hacky absolute positioning.

The operator-highlight trick — toggling a `.active` class that inverts the button's colours — was also Claude's idea:

> *"Instead of storing a DOM reference to the 'last pressed operator button', just query all operator buttons and toggle the class based on `data-value`. That way the CSS does the visual work and the JS stays clean."*

### 4 · Handling edge cases

The conversation covered several tricky cases that are easy to overlook:

| Scenario | Solution Claude suggested |
|---|---|
| Division by zero | Check `curr === 0` before dividing; call `setError()` |
| Chained operators `3 + 4 × 2` | Evaluate the pending operation *before* recording the new one |
| Leading zeros `"05"` | Replace, not append: `if (current === "0") current = digit` |
| Floating-point overflow | Cap with `toPrecision(10)` and guard with `isFinite()` |
| Pressing `.` right after `=` | Prepend `"0"` so display shows `"0."` not `"."` |

### 5 · Adding keyboard support

After the mouse/touch interface was working, Claude added full keyboard support using a single `keydown` listener:

> *"Map `/` to `÷` and `*` to `×` so the number-pad keys work naturally. Also call `event.preventDefault()` on those keys to stop the browser hijacking `/` as a find shortcut."*

### 6 · The "verbose" requirement

The final pass was specifically about over-commenting. Claude's guidance:

> *"Treat the comments as inline documentation for a reader who has never seen JavaScript. Explain not just **what** the code does but **why** — why this guard exists, why the flag is needed, what would break without it."*

Every function in `kalkulator.html` has a JSDoc-style header and inline comments on non-obvious lines. The CSS is organised into named sections (`── Reset / Base`, `── Display Area`, `── Button Grid`, etc.) with a comment before each rule explaining the design decision.

---

## Features

- ✅ Basic arithmetic — `+`, `−`, `×`, `÷`
- ✅ Percentage (`%`) operator
- ✅ Toggle sign (`+/−`)
- ✅ Decimal-point input (duplicate `.` prevented)
- ✅ Chained calculations (`3 + 4 × 2` evaluates correctly)
- ✅ Keyboard input support
- ✅ Division-by-zero guard (shows `Error` in red)
- ✅ Active-operator highlight (the pressed operator turns white)
- ✅ Expression history line above the main number
- ✅ Overflow-safe display (long numbers scroll horizontally)
- ✅ Accessible (`role`, `aria-label`, `aria-live`, `:focus-visible` ring)
- ✅ Zero external dependencies

---

## Usage

1. Download or clone this repository.
2. Open `kalkulator.html` in any modern web browser.
3. That is it — no install step required.

```bash
# clone
git clone https://github.com/Stealth5500/kalkulator.html.git

# open (macOS)
open kalkulator.html/kalkulator.html

# open (Linux)
xdg-open kalkulator.html/kalkulator.html

# open (Windows — PowerShell)
Start-Process kalkulator.html\kalkulator.html
```

---

## Keyboard shortcuts

| Key(s) | Action |
|---|---|
| `0` – `9` | Enter digit |
| `.` | Decimal point |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `Enter` or `=` | Evaluate |
| `Escape` or `Backspace` | All Clear (AC) |
| `%` | Percent |

---

## Code tour — what makes it "verbose"

### HTML
Every `<button>` carries two `data-*` attributes:

```html
<button class="operator" data-action="operator" data-value="÷" aria-label="Divide">÷</button>
```

- `data-action` — tells the JS event handler *which handler to call*
- `data-value` — carries the payload (digit character or operator symbol)

This means the entire button grid is wired up by **one** event listener using delegation — no inline `onclick` handlers scattered through the markup.

### CSS
Sections are labelled like chapters:

```css
/* ── Operator Buttons (÷, ×, −, +) ──────────────────────────────── */
/* Orange accent colour — a classic calculator convention.           */
button.operator { background: #e8831a; color: #fff; }
```

### JavaScript
Every function has a header block that explains its purpose, parameters, and any edge cases:

```js
/**
 * chooseOperator(op)
 * ───────────────────
 * Called when +, −, ×, or ÷ is pressed.
 *
 * If a previous operator is already pending AND the user has typed a
 * second number → evaluate that pending operation first (chained
 * calculation), then store the new operator.
 * ...
 */
```

---

## File structure

```
kalkulator.html/
├── kalkulator.html   ← the entire application (HTML + CSS + JS)
└── README.md         ← this file
```

---

*Built with ❤️ and [Claude](https://claude.ai) by Anthropic.*
