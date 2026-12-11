# Flowchart, Sequence & State-Machine Coordinate Patterns

Source: **[GouTu AI (构图AI)](https://draw.lzkz.top)** — [Flowchart Skill](https://draw.lzkz.top/skills/flowchart) | [Sequence Skill](https://draw.lzkz.top/skills/sequence-diagram) | [State Machine Skill](https://draw.lzkz.top/skills/state-machine).

## 1. Snake Foldback Flowchart (6–9 Steps)

Keep canvas compact (`~860 × 460`) instead of a 1800px-wide strip:
- **Row 1 (L → R, `y = 100`)**: `x = 80`, `320`, `560` (box `160 × 72`)
- **Foldback connector**: right edge of `(560, 100)` → drop down `150 px` → right edge of Row 2 `(560, 260)` using orthogonal `points: [[0,0],[40,0],[40,160],[0,160]]`
- **Row 2 (R → L, `y = 260`)**: `x = 560`, `320`, `80`
- **Decision branches**: when placing a `diamond` (`140 × 100`), route the main happy path forward and the exception path downward or upward to a recovery/end box.

## 2. Sequence Diagram Lifeline Coordinates

For `N` participants (`i = 0, 1, ..., N-1`):
- Participant box: `x = 80 + i * 240`, `y = 60`, `width = 140`, `height = 56`
- Lifeline center X: `cx(i) = 80 + i * 240 + 70 = 150 + i * 240`
- Lifeline element: `type: "line"`, `x = cx(i)`, `y = 116`, `width = 0`, `height = 460`, `points: [[0,0],[0,460]]`, `strokeStyle: "dashed"`
- Message `k` (`k = 1, 2, ...`) from participant `a` to `b`:
  - `my = 160 + (k - 1) * 65`
  - `dx = cx(b) - cx(a)`
  - Arrow: `x = cx(a)`, `y = my`, `width = Math.abs(dx)`, `height = 0`, `points: [[0,0],[dx,0]]`
  - Label text: placed centered between `cx(a)` and `cx(b)` at `y = my - 24`.

## 3. State-Machine Ring / 2-Row Layout

- Top row (Happy path, L → R): `Pending` → `Paid` → `Shipped` → `Completed`
- Bottom row (Exception / recovery paths): `Cancelled`, `Refunding`, `Refunded`
- Color semantics:
  - Initial / Waiting: `#ffec99` / `#f08c00`
  - In-Progress: `#a5d8ff` / `#1971c2`
  - Succeeded Terminal: `#b2f2bb` / `#2f9e44`
  - Cancelled / Failed Terminal: `#ffc9c9` / `#e03131`
