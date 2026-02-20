This page explains how to use `gdshrapt add-types` on the Tower Defence demo, and how to read the output.

> Screenshot
>
> ![add-types output screenshot](https://github.com/elamaunt/GDShrapt-Demo/blob/main/docs/add-types-output.png)

---

## Command

Run from anywhere (point to the demo repo root):

```bash
gdshrapt add-types ./GDShrapt-Demo --diff
```

- First positional argument — path to the Godot project root (folder with `project.godot`).
- `--diff` — show unified diff of proposed changes.
- `--apply` — apply changes to files (Pro).
- `--confidence` — minimum confidence level: `high` (default), `medium`, `low`.
- `--scope` — annotation scope: `variables` (default), `parameters`, `returns`, `all`.
- `--include-return-types` — annotate function return types (`-> Type`).
- `--annotate-void-returns` — add explicit `-> void` to procedures.
- `--update-existing` — re-evaluate and narrow existing annotations.
- `--format text|json` — output format.

---

## Full example output

```text
gdshrapt add-types G:\Coding\Projects\elamaunt\GDShrapt-Demo\ --diff
Operation: Add type annotations

Confidence filter: High

Summary:
  Files analyzed:     22
  Files with changes: 9
  Total annotations:  44

--- a/src/core/constants.gd
+++ b/src/core/constants.gd
@@ -114,7 +114,7 @@

 # Method without return type annotation (duck typing)
 static func get_tower_cost(tower_type):
-       var data = TOWER_DATA.get(tower_type)
+       var data: Dictionary = TOWER_DATA.get(tower_type)
        if data:
                return data.cost
        return 0
--- a/src/entities/enemies/enemy_base.gd
+++ b/src/entities/enemies/enemy_base.gd
@@ -25,7 +25,7 @@
 var path_follow: PathFollow2D = null
 var progress_ratio: float = 0.0
 var _is_dead: bool = false
-var status_effects = []
+var status_effects: Array = []


 func _ready() -> void:
--- a/src/entities/enemies/enemy_fast.gd
+++ b/src/entities/enemies/enemy_fast.gd
@@ -5,17 +5,17 @@


 # Variables without types - duck typing style
-var speed_multiplier = 1.8
+var speed_multiplier: float = 1.8
-var dodge_chance = 0.15
+var dodge_chance: float = 0.15
-var afterimage_enabled = true
+var afterimage_enabled: bool = true
-var last_positions = []
+var last_positions: Array = []
-var max_afterimages = 3
+var max_afterimages: int = 3


 func _ready():
        enemy_type = Constants.EnemyType.FAST

-       var data = Constants.get_enemy_data(enemy_type)
+       var data: Dictionary = Constants.get_enemy_data(enemy_type)
        max_health = data.get("health", 50)
        move_speed = data.get("speed", 160.0)
        gold_reward = data.get("reward", 15)
@@ -50,8 +50,8 @@
 # Show dodge effect
 func _show_dodge_effect():
        if visual:
-               var original_pos = visual.position
+               var original_pos: Vector2 = visual.position
-               var tween = create_tween()
+               var tween: Tween = create_tween()
                tween.tween_property(visual, "position", original_pos + Vector2(10, 0), 0.05)
                tween.tween_property(visual, "position", original_pos - Vector2(10, 0), 0.05)
                tween.tween_property(visual, "position", original_pos, 0.05)
--- a/src/entities/enemies/enemy_tank.gd
+++ b/src/entities/enemies/enemy_tank.gd
@@ -167,7 +167,7 @@


 func apply_poison(duration: float = 5.0) -> void:
-       var poison_timer = get_node_or_null("PoisonTimer")
+       var poison_timer: Timer = get_node_or_null("PoisonTimer")
        if poison_timer:
                poison_timer.wait_time = 1.0
                poison_timer.timeout.connect(take_damage)
--- a/src/entities/projectiles/projectile_aoe.gd
+++ b/src/entities/projectiles/projectile_aoe.gd
@@ -5,10 +5,10 @@


 # AOE specific variables (without types - duck typing)
-var target_position = Vector2.ZERO
+var target_position: Vector2 = Vector2.ZERO
-var aoe_radius = 80.0
+var aoe_radius: float = 80.0
-var has_exploded = false
+var has_exploded: bool = false
-var damage_falloff = true
+var damage_falloff: bool = true


 func _physics_process(delta: float) -> void:
@@ -40,7 +40,7 @@


 func _check_arrival():
-       var distance = global_position.distance_to(target_position)
+       var distance: float = global_position.distance_to(target_position)

        if distance < 15.0:
                _explode()
@@ -60,10 +60,10 @@

 func _deal_aoe_damage():
        # Use physics query to find targets
-       var space = get_world_2d().direct_space_state
+       var space: PhysicsDirectSpaceState2D = get_world_2d().direct_space_state

-       var query = PhysicsShapeQueryParameters2D.new()
+       var query: PhysicsShapeQueryParameters2D = PhysicsShapeQueryParameters2D.new()
-       var shape = CircleShape2D.new()
+       var shape: CircleShape2D = CircleShape2D.new()
        shape.radius = aoe_radius
        query.shape = shape
        query.transform = Transform2D(0, global_position)
@@ -87,7 +87,7 @@

        # Check through Damageable
        if Damageable.can_take_damage(obj):
-               var final_damage = _calculate_damage(obj)
+               var final_damage: int = _calculate_damage(obj)
                Damageable.apply_damage(obj, final_damage)


@@ -102,8 +102,8 @@
        if not "global_position" in target_obj:
                return damage_amount

-       var dist = global_position.distance_to(target_obj.global_position)
+       var dist: float = global_position.distance_to(target_obj.global_position)
-       var falloff_mult = 1.0 - (dist / aoe_radius) * 0.5
+       var falloff_mult: float = 1.0 - (dist / aoe_radius) * 0.5
        falloff_mult = clampf(falloff_mult, 0.5, 1.0)

        return int(damage_amount * falloff_mult)
@@ -114,10 +114,10 @@
                return

        # Quick explosion animation
-       var tween = create_tween()
+       var tween: Tween = create_tween()

        # Increase size
-       var target_scale = Vector2(aoe_radius / 8.0, aoe_radius / 8.0)
+       var target_scale: Vector2 = Vector2(aoe_radius / 8.0, aoe_radius / 8.0)
        tween.tween_property(visual, "scale", target_scale, 0.1)

        # Fade out
--- a/src/entities/towers/tower_aoe.gd
+++ b/src/entities/towers/tower_aoe.gd
@@ -5,20 +5,20 @@


 # Variables without types
-var aoe_radius = 80.0
+var aoe_radius: float = 80.0
-var aoe_damage_falloff = true
+var aoe_damage_falloff: bool = true
-var splash_count = 0
+var splash_count: int = 0
-var enemies_hit_total = 0
+var enemies_hit_total: int = 0


 # Preload AOE projectile
-var aoe_projectile_scene = preload("res://src/scenes/projectiles/projectile_aoe.tscn")
+var aoe_projectile_scene: PackedScene = preload("res://src/scenes/projectiles/projectile_aoe.tscn")


 func _ready():
        tower_type = Constants.TowerType.AOE

-       var data = Constants.get_tower_data(tower_type)
+       var data: Dictionary = Constants.get_tower_data(tower_type)
        damage = data.get("damage", 8)
        attack_range = data.get("range", 120.0)
        fire_rate = data.get("fire_rate", 0.8)
@@ -34,10 +34,10 @@
 func _get_priority_target():
        # AOE targets enemy clusters
        var best_target = null
-       var best_score = 0
+       var best_score: int = 0

        for enemy in enemies_in_range:
-               var score = _calculate_cluster_score(enemy)
+               var score: int = _calculate_cluster_score(enemy)
                if score > best_score:
                        best_score = score
                        best_target = enemy
@@ -47,13 +47,13 @@

 # Calculate enemy "density" around target
 func _calculate_cluster_score(center_enemy):
-       var score = 1
+       var score: int = 1

        for other in enemies_in_range:
                if other == center_enemy:
                        continue

-               var dist = center_enemy.global_position.distance_to(other.global_position)
+               var dist: float = center_enemy.global_position.distance_to(other.global_position)
                if dist <= aoe_radius:
                        score += 1

@@ -66,7 +66,7 @@
                _direct_aoe_damage(target.global_position)
                return

-       var projectile = projectile_scene.instantiate()
+       var projectile: ProjectileBase = projectile_scene.instantiate()

        # setup_aoe instead of setup
        if projectile.has_method("setup_aoe"):
@@ -89,16 +89,16 @@

 # Direct area damage (fallback)
 func _direct_aoe_damage(center_pos):
-       var hit_count = 0
+       var hit_count: int = 0

        for enemy in enemies_in_range:
-               var dist = center_pos.distance_to(enemy.global_position)
+               var dist: float = center_pos.distance_to(enemy.global_position)

                if dist <= aoe_radius:
-                       var final_damage = damage
+                       var final_damage: int = damage

                        if aoe_damage_falloff:
-                               var falloff = 1.0 - (dist / aoe_radius) * 0.5
+                               var falloff: float = 1.0 - (dist / aoe_radius) * 0.5
                                final_damage = int(damage * falloff)

                        if Damageable.can_take_damage(enemy):
--- a/src/entities/towers/tower_base.gd
+++ b/src/entities/towers/tower_base.gd
@@ -128,7 +128,7 @@
                Damageable.apply_damage(target, damage)
                return

-       var projectile = projectile_scene.instantiate()
+       var projectile: ProjectileBase = projectile_scene.instantiate()
        projectile.setup(global_position, target, damage, projectile_speed)
        projectile.modulate = projectile_color

--- a/src/entities/towers/tower_sniper.gd
+++ b/src/entities/towers/tower_sniper.gd
@@ -74,7 +74,7 @@
        var lowest := INF  # inferred as float

        for enemy in enemies_in_range:
-               var health = enemy.get_health()  # inferred from return type
+               var health: int = enemy.get_health()  # inferred from return type
                if health < lowest:
                        lowest = health
                        best = enemy
@@ -87,7 +87,7 @@
        var highest := 0  # inferred as int

        for enemy in enemies_in_range:
-               var health = enemy.get_health()
+               var health: int = enemy.get_health()
                if health > highest:
                        highest = health
                        best = enemy
@@ -107,7 +107,7 @@
        else:
                normal_hits += 1

-       var projectile = projectile_scene.instantiate()
+       var projectile: ProjectileBase = projectile_scene.instantiate()
        projectile.setup(global_position, target, final_damage, projectile_speed)

        if is_crit:
--- a/src/systems/damage_zone.gd
+++ b/src/systems/damage_zone.gd
@@ -14,7 +14,7 @@


 # Untyped array - stores mixed entity types (EnemyBasic, EnemyFast, EnemyTank, etc.)
-var affected_entities = []
+var affected_entities: Array = []


 @onready var tick_timer: Timer = $TickTimer
```

---

## How to read the output

### Summary

- **Files analyzed** — how many `.gd` files the engine scanned.
- **Files with changes** — how many files have at least one proposed annotation.
- **Total annotations** — total number of type annotations to add or update.
- **Confidence filter** — which confidence level was used (`High` by default).

### Diff format

The output uses standard unified diff format. Each hunk shows:

```diff
-var speed_multiplier = 1.8
+var speed_multiplier: float = 1.8
```

The only change is the added `: Type` annotation — the rest of the line stays the same.

---

## What gets annotated

### Variables (class and local)

The engine infers types from:

| Source | Example |
|--------|---------|
| Literal initializer | `var x = 5` → `var x: int = 5` |
| Constructor call | `var shape = CircleShape2D.new()` → `var shape: CircleShape2D = ...` |
| Method return type | `var health = enemy.get_health()` → `var health: int = ...` |
| `preload()` result | `var scene = preload("res://...")` → `var scene: PackedScene = ...` |
| `get_node()` with scene data | `var timer = get_node_or_null("Timer")` → `var timer: Timer = ...` |
| Property access | `var pos = visual.position` → `var pos: Vector2 = ...` |
| Engine API return | `var space = get_world_2d().direct_space_state` → `var space: PhysicsDirectSpaceState2D = ...` |
| Binary expression | `var dist = a.distance_to(b)` → `var dist: float = ...` |

### Return types (with `--include-return-types`)

```bash
gdshrapt add-types -p . --include-return-types
```

Adds `-> Type` based on return statement analysis across all branches.

### Void returns (with `--annotate-void-returns`)

```bash
gdshrapt add-types -p . --include-return-types --annotate-void-returns
```

Adds explicit `-> void` to procedures that have no return value.

### Updating existing annotations (with `--update-existing`)

```bash
gdshrapt add-types -p . --update-existing
```

Re-evaluates existing annotations and narrows them when possible (e.g. `Node` → `Sprite2D`).

---

## Confidence levels

| Level | Meaning | Example |
|-------|---------|---------|
| **High** | Type provably correct from static analysis | `var x = 5` → `int`, `CircleShape2D.new()` → `CircleShape2D` |
| **Medium** | Inferred from call sites or cross-file analysis | Method return type from inherited class |
| **Low** | Heuristic or duck-typed inference | Container element type from usage patterns |

Default is `--confidence high` — only provably correct annotations.

---

## What is NOT annotated

GDShrapt skips annotations when:

- Variable already has a type annotation (unless `--update-existing`)
- Variable is a constant (`const`)
- Type cannot be determined (no initializer, no call site evidence)
- Type would be `Variant` (not useful to annotate)
- Confidence is below the selected threshold

---

## Annotation categories in the demo

The 44 annotations in the demo output break down as:

| Category | Count | Example |
|----------|-------|---------|
| Literal inference | 16 | `var x = 1.8` → `float`, `var x = true` → `bool` |
| Constructor calls | 6 | `CircleShape2D.new()`, `PhysicsShapeQueryParameters2D.new()` |
| Method return types | 8 | `get_health()` → `int`, `distance_to()` → `float` |
| Engine API returns | 5 | `get_world_2d().direct_space_state` → `PhysicsDirectSpaceState2D` |
| `preload()` results | 1 | `preload("res://...tscn")` → `PackedScene` |
| Scene node resolution | 1 | `get_node_or_null("PoisonTimer")` → `Timer` |
| `instantiate()` results | 3 | `projectile_scene.instantiate()` → `ProjectileBase` |
| Bare containers | 4 | `var x = []` → `Array` |

---

## CI integration

Use `--diff` in CI to verify no new untyped variables are introduced:

```bash
gdshrapt add-types -p . --diff --confidence high
```

If the diff is non-empty, there are variables that could be typed.

### GitHub Actions example

```yaml
- name: Check type annotations
  run: |
    dotnet tool install -g GDShrapt.CLI
    OUTPUT=$(gdshrapt add-types . --diff --confidence high)
    if echo "$OUTPUT" | grep -q "^---"; then
      echo "Untyped variables found:"
      echo "$OUTPUT"
      exit 1
    fi
```

---

## Practical workflow

1) Preview what would be annotated:

```bash
gdshrapt add-types -p . --diff
```

2) Apply annotations (Pro):

```bash
gdshrapt add-types -p . --apply
```

3) Include return types:

```bash
gdshrapt add-types -p . --diff --include-return-types
```

4) Narrow existing annotations:

```bash
gdshrapt add-types -p . --diff --update-existing
```

5) JSON output for tooling:

```bash
gdshrapt add-types -p . --format json
```

---

## Tips for contributors

When reporting issues, include:

- the command you ran,
- the diff hunk that looks wrong,
- the code context around the variable,
- the expected type vs. what was inferred.

If a variable gets annotated with a wider type than expected (e.g. `Node` instead of `Sprite2D`), that's a type inference improvement opportunity — it usually means the engine needs better return type resolution or scene node tracking for that case.

---
