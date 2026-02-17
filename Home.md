# GDShrapt-Demo Wiki

This wiki documents how to use the **GDShrapt Tower Defence Demo** project to evaluate GDShrapt’s semantic analysis features (especially **safe project‑wide rename** and **find references**).

If you’re new, start here:

1. **Getting Started** (this page) — clone the demo, install the CLI, run the first commands
2. **Find Refs** — understand how GDShrapt groups references (definitions, overrides, signals, duck‑typed, contract strings, unrelated same‑name)
3. (Optional) **Rename Safety Model** — read the main project wiki page that explains confidence levels and why some edits are preview‑only

---

## Who this demo is for

- Godot teams who want safer refactors than “text rename”
- Tooling / engine programmers validating semantic analysis on real GDScript patterns
- CI/CD users who want offline, repo‑only checks and refactors

---

## What this demo contains

- A playable **Tower Defence** project (Godot 4.2+)
- Intentional mix of GDScript patterns:
  - Inheritance overrides + `super` calls
  - Signals (code + `.tscn` connections)
  - Duck‑typed call sites (`obj.some_method(...)`)
  - Contract strings (`has_method("...")`, etc.)
- A stable reference scenario for rename + find‑refs:
  - `Entity.take_damage` and derived overrides
  - Signal connections that reference the method
  - Duck‑typed call sites that may or may not be safely attributable

Repository structure (high level):

```
src/
  autoload/
  core/
  entities/
  systems/
  ui/
  scenes/
docs/
```

---

## Getting started

### 1) Clone the demo project

```bash
git clone https://github.com/elamaunt/GDShrapt-Demo.git
cd GDShrapt-Demo
```

### 2) Install GDShrapt CLI (alpha)

Install as a global .NET tool:

```bash
dotnet tool install -g GDShrapt.CLI --version 6.0.0-alpha.4
```

Verify:

```bash
gdshrapt --version
gdshrapt --help
```

If you already installed it, update:

```bash
dotnet tool update -g GDShrapt.CLI --version 6.0.0-alpha.4
```

### 3) Run analysis on the demo

From the repository root:

```bash
gdshrapt analyze .
```

### 4) Try the two “headline” commands

Find all references (grouped by kind):

```bash
gdshrapt find-refs take_damage -p .
```

Preview a safe project-wide rename:

```bash
gdshrapt rename take_damage take_damage_renamed -p . --diff
```

Apply only strict edits:

```bash
gdshrapt rename take_damage take_damage_renamed -p . --apply
```

---

## Key concepts used in this demo

### Confidence-aware safety

GDShrapt separates edits into tiers:

- **Strict** — proven semantic reference (safe to apply)
- **Potential** — duck‑typed / dynamic call sites (reported, not applied by default)
- **Contract strings** — string-based API contracts (preview-only unless explicitly included)

In this demo, you can observe all three tiers in a single scenario.

### Code + scene awareness

Find‑refs and rename include both:

- GDScript code references (calls, overrides, signal `connect(...)`)
- Scene references in `.tscn` (signal connections)

---

## Wiki pages

- **Find Refs** — how to read the output and what each section means

If you need the underlying theory (confidence levels, provenance), see the main repo wiki:
- https://github.com/elamaunt/GDShrapt/wiki

---

## Troubleshooting

### `gdshrapt` not found after install

Restart your terminal, or ensure the dotnet tools path is on `PATH`:

- Windows: `%USERPROFILE%\.dotnet\tools`
- macOS/Linux: `~/.dotnet/tools`

### Demo project path issues (Windows)

Use `-p .` from the repo root, or pass an absolute path to the project folder that contains `project.godot`.

---

## License

Demo project code: MIT License.

