# 

This page explains how to use `gdshrapt find-refs` on the Tower Defence demo, and how to read the output.

> Screenshot (optional): replace the placeholder below with your uploaded image path.
>
> ![find-refs output screenshot](docs/find-refs-output.png)

---

## Command

Run from anywhere (point `-p` to the demo repo root):

```bash
gdshrapt find-refs take_damage -p ./GDShrapt-Demo --explain
```

- `take_damage` — symbol name to search.
- `-p, --project` — path to the Godot project root (folder with `project.godot`).
- `--explain` — adds **proof/evidence** for potential (duck-typed) references and clarifies why a group exists.

---

## Full example output

```text
gdshrapt find-refs take_damage -p G:\Coding\Projects\elamaunt\GDShrapt-Demo\ --explain
Found 15 reference(s) to 'take_damage':
Symbol: take_damage
Kind: method
Declared in: Entity (src/entities/entity.gd:54)

Entity (src/entities/entity.gd:54)
  54:0..16 [def]
    func take_damage(amount: int = 1) -> void:

Overrides (3):
├── EnemyBasic (src/entities/enemies/enemy_basic.gd:42)
│   42:0..16 [override] Method override in derived class
│     func take_damage(amount: int = 1) -> void:
│   44:7..18 [call-super] super.take_damage() call in derived class
│     super.take_damage(actual_damage)
├── EnemyFast (src/entities/enemies/enemy_fast.gd:37)
│   37:0..16 [override] Method override in derived class
│     func take_damage(amount = 1):
│   42:7..18 [call-super] super.take_damage() call in derived class
│     super.take_damage(amount)
└── EnemyTank (src/entities/enemies/enemy_tank.gd:68)
    68:0..16 [override] Method override in derived class
      func take_damage(amount: int = 1) -> void:
    73:8..19 [call-super] super.take_damage() call in derived class
      super.take_damage(final_damage)

Potential references (duck-typed) (2):
  src/core/damageable.gd
    19:6..17 [potential] Duck-typed access on 'obj'
      obj.take_damage(amount)
      Promoted: all evidence types covered
      Proof:
        1. EnemyBase (inherits Entity) via enemy at tower_aoe.gd:L104
        2. EnemyBase (inherits Entity) via target at tower_base.gd:L127
        3. Signal param Area2D - project Area2D descendants with take_damage: EnemyBasic, EnemyFast, EnemyTank, Entity (all covered)
        (filtered by scene collision_layer)
      Evidence for 'obj':

        #1 src/entities/towers/tower_aoe.gd:104  EnemyBase (element of Array[EnemyBase])
          src/entities/towers/tower_aoe.gd:105  enemy
            src/entities/towers/tower_aoe.gd:94  for enemy in enemies_in_range

        #2 src/entities/projectiles/projectile_base.gd:98  Area2D (arg at Damageable.apply_damage())
          src/entities/projectiles/projectile_base.gd:99  target_node
            src/entities/projectiles/projectile_base.gd:94  area
              src/entities/projectiles/projectile_base.gd:27  ProjectileBase.area_entered signal -> _on_area_entered(area: Area2D)
              src/systems/damage_zone.gd:24  DamageZone.area_entered signal -> _on_area_entered(area: Area2D)

        #3 src/entities/towers/tower_base.gd:127  EnemyBase (arg at Damageable.apply_damage())
          src/entities/towers/tower_base.gd:128  target
            src/entities/towers/tower_basic.gd:42  target
            src/entities/towers/tower_base.gd:123  current_target
  src/systems/damage_zone.gd
    61:10..21 [potential] Duck-typed access on 'entity'
      entity.take_damage(damage_per_tick)
      Promoted: all evidence types covered
      Proof:
        1. Signal param Area2D - project Area2D descendants with take_damage: EnemyBasic, EnemyFast, EnemyTank, Entity (all covered)
        (filtered by scene collision_layer)
      Evidence for 'entity':

        #1 src/entities/projectiles/projectile_base.gd:27  Area2D (via ProjectileBase.area_entered -> _on_area_entered() -> affected_entities)
          src/systems/damage_zone.gd:47  affected_entities.append(area) <- _on_area_entered(area: Area2D) <- ProjectileBase.area_entered signal

        #2 src/systems/damage_zone.gd:24  Area2D (via DamageZone.area_entered -> _on_area_entered() -> affected_entities)
          src/systems/damage_zone.gd:47  affected_entities.append(area) <- _on_area_entered(area: Area2D) <- DamageZone.area_entered signal

Signal connections (2):
  Code (1):
    src/entities/enemies/enemy_tank.gd
      173:2 timeout.connect() -> EnemyTank.take_damage
        poison_timer.timeout.connect(take_damage)
  Scene (1):
    src/scenes/enemies/enemy_tank.tscn
      39:0 timeout.connect() -> EnemyTank.take_damage
        [connection signal="timeout" from="PoisonTimer" to="." method="take_damage"]

Contract strings (2):
  (string-based API contracts, not auto-applied in rename; use rename --include-contract-strings)
  src/core/damageable.gd
    13:24..36
      return obj.has_method("take_damage") and obj.has_method("is_alive")
  src/systems/damage_zone.gd
    60:24..36
      if entity.has_method("take_damage"):

Unrelated symbols with same name (1):
  (independent type hierarchy, not affected by rename)
  GameManager (src/autoload/game_manager.gd:75)
    75:0..16 [def]
      func take_damage(amount: int) -> void:
    114:1..12 [call]
      take_damage(1)

Summary:
  Definition: 1
  Overrides: 3
  Super calls: 3
  Potential (duck-typed): 2
  Signals: 2 (code: 1, scene: 1)
  Contract strings: 2
  Unrelated: 1 (2 refs)
    GameManager: 2 refs (def: 1, call: 1)
  Total references: 15
```

---

## How to read the output

### Header

- **Found N reference(s)** — total entries shown, including definitions/overrides/calls/strings/signals.
- **Symbol / Kind / Declared in** — the *target semantic symbol* the tool resolved as the “main” match.
  - Here it is `Entity.take_damage` (method declared in `src/entities/entity.gd:54`).

### Location format

Locations are printed as:

- `line:col..end` for the token span, e.g. `54:0..16`
- plus a tag in brackets, e.g. `[def]`, `[override]`, `[call-super]`, `[potential]`

This makes it easy to map entries back to code and to keep output stable when lines shift.

---

## Sections

### Definition

```
Entity ... [def]
  func take_damage(...)
```

This is the canonical declaration. Everything else is grouped relative to it.

### Overrides

```
Overrides (3):
  EnemyBasic ...
  EnemyFast ...
  EnemyTank ...
```

These are *method overrides in derived classes*, plus the corresponding `super.take_damage(...)` call sites.

Tags:
- `[override]` — method override (same member name, derived type)
- `[call-super]` — `super.take_damage(...)` calls

Why this matters:
- Rename must update both the override signatures and every `super` call.

### Potential references (duck-typed)

These are call sites where the receiver type is not proven statically (GDScript is dynamic), so the tool classifies them as **potential**.

Example:

- `obj.take_damage(amount)` where `obj` could be multiple runtime types.

In `--explain` mode, GDShrapt shows:

- **Promoted: all evidence types covered** — meaning the engine found enough independent evidence that the dynamic receiver set is fully covered by known types that implement the symbol.
- **Proof** — a short list of “why we believe this call targets the symbol”.
- **Evidence** — concrete provenance paths that led to candidate receiver types (signals, collections, assignments).

Important:
- These are surfaced as **potential** because the call is still dynamic in the language.
- In `rename`, these are preview-only unless you choose a policy that allows them (or you tighten your code/types).

### Signal connections

These are method references used by signals. GDShrapt finds them in:

- **Code**: `poison_timer.timeout.connect(take_damage)`
- **Scenes**: `.tscn` connection lines such as `method="take_damage"`

Tags:
- `timeout.connect() -> EnemyTank.take_damage` shows what GDShrapt resolved the signal handler to.

Why this matters:
- A rename that misses `.tscn` connections breaks runtime behavior but passes compilation.

### Contract strings

These are string literals that act like an API contract:

- `has_method("take_damage")`
- (in general: `call("...")`, `emit_signal("...")`, etc.)

GDShrapt reports them separately because blindly rewriting strings can be risky:
- Some strings are data, not symbol names.
- Some strings are part of external protocols, UI labels, save formats, etc.

In `rename`, contract strings are **preview-only by default**, and you apply them explicitly:

```bash
gdshrapt rename take_damage take_damage_renamed --diff --include-contract-strings
```

### Unrelated symbols with same name

GDScript allows unrelated types to define the same member name. Here:

- `GameManager.take_damage` is a different method in an independent type hierarchy.

GDShrapt reports these so you can avoid accidental “rename by string match” behavior.

---

## Practical workflow

1) Use `find-refs` to understand what you’re about to touch:

```bash
gdshrapt find-refs take_damage -p . --explain
```

2) Preview rename:

```bash
gdshrapt rename take_damage take_damage_renamed -p . --diff --explain
```

3) Apply strict edits:

```bash
gdshrapt rename take_damage take_damage_renamed -p . --apply
```

4) If (and only if) you want to rewrite contract strings:

```bash
gdshrapt rename take_damage take_damage_renamed -p . --apply --include-contract-strings
```

---

## Tips for contributors

When reporting issues, include:

- the command you ran (with `-p`),
- the output section that looks wrong,
- a minimal snippet of code around the reported lines.

If you have a case where a dynamic call should be “strict” but shows up as “potential”, that’s a high-value bug report: it usually means we can improve evidence/provenance or type narrowing.
