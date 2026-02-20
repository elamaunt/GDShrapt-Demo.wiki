# dead‐code

This page explains how to use `gdshrapt dead-code` on the Tower Defence demo, and how to read the output.

> Screenshot
>
> ![dead-code output screenshot](https://github.com/elamaunt/GDShrapt-Demo/blob/main/docs/dead-code-output.png)

---

## Command

Run from anywhere (point `-p` to the demo repo root):

```bash
gdshrapt dead-code -p ./GDShrapt-Demo
```

- `-p, --project` — path to the Godot project root (folder with `project.godot`).
- `--explain` — show evidence details for each item (virtual/entrypoint status, reflection sites).
- `--exclude-tests` — skip test files from analysis.
- `--show-suppressed` — show items suppressed by reflection patterns (hidden by default).
- `--fail-if-found` — exit with code 2 if any dead code is found (CI gating).
- `--kind` — filter by kind: `Variable`, `Function`, `Signal`, `Parameter`, `Unreachable`.
- `--top N` — limit output to top N files by dead code count.

---

## Full example output

```text
gdshrapt dead-code G:\Coding\Projects\elamaunt\GDShrapt-Demo\
Loading project: G:\Coding\Projects\elamaunt\GDShrapt-Demo\
Dead Code Analysis: 53 items found

Top files:
  src/entities/enemies/enemy_tank.gd  7
  src/core/constants.gd               6
  src/entities/towers/tower_basic.gd  6
  src/autoload/events.gd              4
  src/entities/towers/tower_aoe.gd    4

By kind:
  Variable: 2  Function: 42  Signal: 4  Constant: 5

By confidence:
  Strict: 53

Legend:
  VNR Variable never read
  FNC Function has no callers
  SNE Signal never emitted
  CNU Constant never used

src\entities\enemies\enemy_tank.gd:
  124:5 Function: set_shield           [FNC]
  128:5 Function: get_shield           [FNC]
  132:5 Function: get_shield_percent   [FNC]
  142:5 Function: set_damage_reduction [FNC]
  146:5 Function: set_special_ability  [FNC]
  150:5 Function: use_special_ability  [FNC]
  169:5 Function: apply_poison         [FNC]

src\core\constants.gd:
  33:6 Constant: STARTING_GOLD     [CNU]
  34:6 Constant: STARTING_HEALTH   [CNU]
  35:6 Constant: BASE_ENEMY_REWARD [CNU]
  91:6 Constant: ENEMY_COLORS      [CNU]
  98:6 Constant: TOWER_COLORS      [CNU]
  116:12 Function: get_tower_cost  [FNC]

src\entities\towers\tower_basic.gd:
  64:5 Function: get_shots_fired    [FNC]
  68:5 Function: get_total_damage   [FNC]
  72:5 Function: get_enemies_killed [FNC]
  76:5 Function: add_damage_dealt   [FNC]
  80:5 Function: add_enemy_killed   [FNC]
  84:5 Function: get_stats          [FNC]

src\autoload\events.gd:
  27:7 Signal: tower_sold      [SNE]
  46:7 Signal: game_paused     [SNE]
  47:7 Signal: game_resumed    [SNE]
  62:7 Signal: ui_notification [SNE]

src\entities\towers\tower_aoe.gd:
  112:5 Function: set_aoe_radius   [FNC]
  116:5 Function: get_aoe_radius   [FNC]
  120:5 Function: enable_falloff   [FNC]
  124:5 Function: get_splash_stats [FNC]

src\entities\enemies\enemy_fast.gd:
  69:5 Function: modify_speed       [FNC]
  77:5 Function: get_dodge_chance   [FNC]
  82:5 Function: set_dodge_chance   [FNC]
  87:5 Function: toggle_afterimages [FNC]

src\systems\tower_placer.gd:
  141:5 Function: get_selected_type    [FNC]
  267:5 Function: is_position_occupied [FNC]
  272:5 Function: free_position        [FNC]

src\entities\enemies\enemy_basic.gd:
  77:5 Function: get_armor            [FNC]
  81:5 Function: get_armor_percent    [FNC]
  85:5 Function: get_effective_health [FNC]

src\entities\towers\tower_sniper.gd:
  132:5 Function: set_targeting_mode [FNC]
  136:5 Function: get_targeting_mode [FNC]
  140:5 Function: get_crit_stats     [FNC]

src\systems\enemy_spawner.gd:
  38:4 Variable: current_wave_index     [VNR]
  115:5 Function: get_wave_enemy_count  [FNC]
  121:5 Function: get_remaining_enemies [FNC]

src\ui\tower_button.gd:
  69:5 Function: get_tower_type [FNC]
  73:5 Function: get_cost       [FNC]

src\entities\enemies\enemy_base.gd:
  60:5 Function: apply_status   [FNC]
  64:5 Function: clear_statuses [FNC]

src\core\damageable.gd:
  25:12 Function: check_alive    [FNC]
  47:12 Function: has_capability [FNC]

src\entities\towers\tower_base.gd:
  154:5 Function: show_range_visual [FNC]
  170:5 Function: get_sell_value    [FNC]

src\autoload\game_manager.gd:
  20:4 Variable: selected_tower_type [VNR]

src\systems\damage_zone.gd:
  65:5 Function: get_entity_count [FNC]

Tip: Use --explain to see evidence details for each item
```

---

## How to read the output

### Header

- **Dead Code Analysis: N items found** — total dead code items across the project.

### Top files

The files with the most dead code items, sorted descending. Helps prioritize cleanup.

### By kind

Breakdown of dead code by category. Only non-zero kinds are shown (use `--verbose` to see all).

| Kind | Meaning |
|------|---------|
| Variable | Class/local variables never read |
| Function | Methods with no callers (cross-file) |
| Signal | Signals never emitted or connected |
| Constant | Constants with no references |
| Parameter | Parameters never used in method body |
| Unreachable | Code after `return`/`break`/`continue` |
| EnumValue | Enum members with no usage |
| InnerClass | Inner classes with no instantiation |

### By confidence

| Level | Meaning |
|-------|---------|
| **Strict** | Provably dead — no references found anywhere in the project |
| **Potential** | Possibly dead — has `@export`/`@onready` or duck-typed access |
| **NameMatch** | Heuristic — name-based matching only |

### Legend

Shows only the reason codes present in the current results.

---

## Reason codes

Each item has a reason code tag (e.g. `[FNC]`) explaining **why** it was flagged:

| Code | Meaning |
|------|---------|
| `VNR` | Variable Never Read |
| `VEX` | Variable has `@export` (engine-visible, may be set from inspector) |
| `VOR` | Variable has `@onready` (engine-managed initialization) |
| `FNC` | Function has No Callers |
| `FDT` | Function may be called via Duck-Typing |
| `SNE` | Signal Never Emitted (and has no connections) |
| `SCB` | Signal Connected But never emitted |
| `CNU` | Constant Never Used |
| `PNU` | Parameter Never Used |
| `UCR` | Unreachable Code |
| `ENU` | Enum value Never Used |
| `ICU` | Inner Class Unused |

---

## Item format

Each item is printed as:

```
  line:col Kind: name  [REASON] [Confidence] [@export]
```

- `line:col` — position in the file (1-based line, 0-based column)
- `Kind` — Variable, Function, Signal, Constant, etc. (color-coded in terminal)
- `name` — the symbol name
- `[REASON]` — reason code (see table above)
- `[Confidence]` — shown only when not Strict (e.g. `[Potential]`)
- `[@export]` — shown when the variable has `@export` or `@onready`

---

## Reflection-aware suppression

GDShrapt detects **reflection patterns** that make symbols reachable at runtime, even without static call sites:

| Pattern | Suppresses |
|---------|-----------|
| `get_method_list()` + `call()` / `callv()` | Unused functions |
| `get_property_list()` + `get()` / `set()` | Unused variables |
| `get_signal_list()` + `emit_signal()` | Unused signals |

Items reachable via reflection are **suppressed by default**. Use `--show-suppressed` to inspect them:

```bash
gdshrapt dead-code -p . --show-suppressed
```

Each suppressed item shows evidence:

```
  65:5 Function: test_can_parse_multiline_dialogue <- get_method_list() + call() at runner.gd:42
```

---

## Sections

### Per-file grouping

Items are grouped by file, sorted by file path. Within each file, items are sorted by line number.

### Summary sections

| Section | Description |
|---------|-------------|
| **Top files** | Files with most dead code (default top 5, configurable with `--top N`) |
| **By kind** | Item count per category |
| **By confidence** | Item count per confidence level |
| **Suppressed by reflection** | Count of reflection-suppressed items (shown with `--show-suppressed`) |
| **Legend** | Reason codes present in results |
| **Tip** | Contextual suggestion for an unused option |

---

## What is NOT flagged

GDShrapt avoids false positives by excluding:

- **Engine callbacks** — `_ready()`, `_process()`, `_input()`, `_physics_process()`, `_draw()`, and other Godot lifecycle methods
- **Virtual overrides** — methods that override a base class method
- **Autoload symbols** — globals may be referenced from other scripts by autoload name
- **Underscore-prefixed** — `_var`, `_method` — convention for intentionally unused
- **Reflection-reachable** — symbols accessed via `get_method_list()` + `call()` patterns
- **Framework test methods** — `test_*` prefixed methods in test classes

---

## CI integration

Use `--fail-if-found` to gate CI pipelines:

```bash
gdshrapt dead-code -p . --exclude-tests --fail-if-found
```

Exit codes:
- `0` — no dead code found
- `2` — dead code found

### GitHub Actions example

```yaml
- name: Check for dead code
  run: |
    dotnet tool install -g GDShrapt.CLI
    gdshrapt dead-code . --exclude-tests --fail-if-found
```

---

## Practical workflow

1) Scan the project:

```bash
gdshrapt dead-code -p .
```

2) Focus on a specific kind:

```bash
gdshrapt dead-code -p . --kind Signal
```

3) Get evidence for each item:

```bash
gdshrapt dead-code -p . --explain
```

4) Inspect reflection-suppressed items:

```bash
gdshrapt dead-code -p . --show-suppressed
```

5) Gate CI:

```bash
gdshrapt dead-code -p . --exclude-tests --fail-if-found
```

---

## Tips for contributors

When reporting issues, include:

- the command you ran (with `-p`),
- the item that looks like a false positive or false negative,
- the code around the reported lines,
- whether the symbol is accessed via reflection, signals, or `@export`.

If you have a case where a symbol is flagged as dead but is actually used at runtime (e.g. via `call("name")`), that's a high-value bug report: it usually means we can improve reflection detection or evidence tracking.

---
