# C&C Generals Zero Hour - INI Templates

Quick-start templates for creating custom units, vehicles, structures, and more.

## Templates Included

| File | Description |
|------|-------------|
| `infantry_template.ini` | Basic infantry unit with weapon |
| `vehicle_with_turret_template.ini` | Tank/vehicle with rotating turret |
| `dual_turret_vehicle_template.ini` | Vehicle with two independent turrets |
| `aircraft_template.ini` | Jets and helicopters with multiple hardpoints |
| `structure_template.ini` | Buildings, defensive turrets, and tech buildings |

## How to Use

1. **Copy** the template you need
2. **Rename** all instances of "My..." to your unit name
3. **Modify** values (damage, health, range, etc.)
4. **Replace** model names with your W3D model names
5. **Update** bone names to match your 3D model

## Key Concepts

### Weapon Slots

Units can have up to 3 weapons:
- `PRIMARY` - Main weapon (slot 0)
- `SECONDARY` - Secondary weapon (slot 1)
- `TERTIARY` - Third weapon (slot 2)

### Hardpoint Bones

Your 3D model needs bones for weapons to work:
- `MUZZLE` or `MUZZLE01` - Where bullets/projectiles spawn
- `TURRET` - Turret rotation point
- `BARREL` - Barrel pitch point

Multiple barrels use numbered bones: `MUZZLE01`, `MUZZLE02`, `MUZZLE03`, etc.

### KindOf Flags

Common classification flags:
```
INFANTRY        - Foot soldiers
VEHICLE         - Ground vehicles
AIRCRAFT        - Flying units
STRUCTURE       - Buildings
CAN_ATTACK      - Can attack enemies
IMMOBILE        - Cannot move
```

### Module Tags

Each module needs a unique tag:
```ini
Body = ActiveBody ModuleTag_Body           ; Health system
Draw = W3DModelDraw ModuleTag_Draw         ; 3D rendering
Behavior = AIUpdateInterface ModuleTag_AI  ; AI logic
```

## Quick Start: New Infantry

1. Copy `infantry_template.ini`
2. Find/replace:
   - `MyInfantry` -> `YourUnitName`
   - `AIRanger` -> `YourModelName`
3. Adjust:
   - `BuildCost = 300` -> your price
   - `MaxHealth = 100.0` -> your health
   - `PrimaryDamage = 10.0` -> your damage

## Quick Start: New Tank

1. Copy `vehicle_with_turret_template.ini`
2. Find/replace:
   - `MyTank` -> `YourTankName`
   - `AVCrusader` -> `YourModelName`
3. Make sure your model has:
   - `TURRET` bone for rotation
   - `BARREL` bone for pitch (optional)
   - `MUZZLE` bone for firing
4. Match turret speeds in both Draw and AI sections

## Quick Start: Dual Turrets

1. Copy `dual_turret_vehicle_template.ini`
2. Your model needs:
   - `TURRET01`, `BARREL01`, `MUZZLE01` for primary turret
   - `TURRET02`, `BARREL02`, `MUZZLE02` for secondary turret
3. Configure each turret in AI section:
   - `ControlledWeaponSlots = PRIMARY` for main turret
   - `ControlledWeaponSlots = SECONDARY` for secondary turret

## Tips

- **Test incrementally** - Make small changes and test
- **Check bone names** - Most issues are mismatched bone names
- **Turret sync** - TurretTurnRate must match between Draw and AI
- **Weapon slots** - Make sure WeaponFireFXBone matches the weapon slot (PRIMARY, SECONDARY, etc.)

## Reference

See the main [MODDING_GUIDE.md](../MODDING_GUIDE.md) for complete documentation.
