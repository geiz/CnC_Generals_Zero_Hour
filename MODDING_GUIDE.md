# Command & Conquer Generals Zero Hour - Complete Modding Guide

This guide provides templates and examples for modding C&C Generals Zero Hour, covering units, weapons, hardpoints, and the module system.

## Table of Contents

1. [Overview](#overview)
2. [INI File Structure](#ini-file-structure)
3. [Unit Templates](#unit-templates)
4. [Weapon Templates](#weapon-templates)
5. [Hardpoints and Bones](#hardpoints-and-bones)
6. [Module System](#module-system)
7. [Complete Examples](#complete-examples)

---

## Overview

### How Modding Works

C&C Generals uses **INI files** for game data configuration. The engine parses these files at runtime to create templates for:

- **Objects** (units, structures, projectiles)
- **Weapons** (damage, range, effects)
- **Upgrades** (unit improvements)
- **Special Powers** (general abilities)
- **FX/Audio** (visual and sound effects)

### Key Concepts

| Concept | Description |
|---------|-------------|
| **ThingTemplate** | Base definition for any game object |
| **Module** | Behavior component attached to objects |
| **WeaponSet** | Collection of weapons for different conditions |
| **ArmorSet** | Damage resistance configuration |
| **KindOf** | Classification flags for object types |
| **Hardpoint/Bone** | 3D model attachment points for weapons/effects |

---

## INI File Structure

### Basic Syntax

```ini
; Comments start with semicolon
Object MyUnitName
  ; Properties go here
  Property = Value

  ; Nested blocks use indentation
  Draw = W3DModelDraw ModuleTag_Draw
    DefaultModelConditionState
      Model = MyModel
    End
  End
End
```

### Data Types

| Type | Example | Description |
|------|---------|-------------|
| Integer | `100` | Whole numbers |
| Real/Float | `1.5` | Decimal numbers |
| Percentage | `50%` | Percentage values |
| Boolean | `Yes` / `No` | True/false |
| String | `"My Text"` | Text values |
| Coord3D | `X:0 Y:0 Z:10` | 3D coordinates |
| RGB | `R:255 G:128 B:0` | Color values |

---

## Unit Templates

### Basic Infantry Unit

```ini
;------------------------------------------------------------------------------
Object MyCustomInfantry

  ; === IDENTITY ===
  Side = America                           ; Faction: America, China, GLA
  EditorSorting = INFANTRY

  ; === CLASSIFICATION FLAGS (KindOf) ===
  KindOf = PRELOAD SELECTABLE CAN_ATTACK CAN_CAST_REFLECTIONS INFANTRY SCORE

  ; === DISPLAY ===
  DisplayName = OBJECT:MyInfantry
  SelectPortrait = MyInfantryPortrait
  ButtonImage = MyInfantryButton

  ; === BUILD/COST ===
  BuildCost = 300
  BuildTime = 5.0                          ; Seconds
  Prerequisites
    Object = AmericaBarracks
  End

  ; === STATS ===
  VisionRange = 150
  ShroudClearingRange = 200

  ; === GEOMETRY (collision/selection) ===
  Geometry = CYLINDER
  GeometryMajorRadius = 7.0
  GeometryMinorRadius = 7.0
  GeometryHeight = 12.0
  GeometryIsSmall = Yes

  ; === SHADOW ===
  Shadow = SHADOW_DECAL
  ShadowSizeX = 14
  ShadowSizeY = 14
  ShadowTexture = ShadowI

  ; === BODY MODULE (health/damage states) ===
  Body = ActiveBody ModuleTag_Body
    MaxHealth = 100.0
    InitialHealth = 100.0

    ; Subdual damage (non-lethal)
    SubdualDamageCap = 100
    SubdualDamageHealRate = 500
    SubdualDamageHealAmount = 50
  End

  ; === DRAW MODULE (3D model) ===
  Draw = W3DModelDraw ModuleTag_Draw

    ; Default state
    DefaultModelConditionState
      Model = MyInfantry
      WeaponFireFXBone = PRIMARY Muzzle
      WeaponLaunchBone = PRIMARY Muzzle
    End

    ; When moving
    ModelConditionState = MOVING
      Model = MyInfantry
      Animation = MyInfantry.MyInfantry
      AnimationMode = LOOP
    End

    ; When firing
    ModelConditionState = FIRING_A
      Model = MyInfantry
      Animation = MyInfantry.MyInfantryFire
      AnimationMode = ONCE
    End

    ; When damaged
    ModelConditionState = DAMAGED
      Model = MyInfantry_D
    End

    ; When really damaged
    ModelConditionState = REALLYDAMAGED
      Model = MyInfantry_D
    End

  End

  ; === WEAPONS ===
  WeaponSet
    Conditions = None
    Weapon = PRIMARY MyInfantryGun
  End

  ; === ARMOR ===
  ArmorSet
    Conditions = None
    Armor = InfantryArmor
  End

  ; === LOCOMOTOR (movement) ===
  Locomotor = SET_NORMAL InfantryLocomotor

  ; === AI UPDATE ===
  Behavior = AIUpdateInterface ModuleTag_AI
    AutoAcquireEnemiesWhenIdle = Yes
    MoodAttackCheckRate = 500
  End

  ; === EXPERIENCE/VETERANCY ===
  Behavior = ExperienceUpdate ModuleTag_Experience
  End

  ExperienceValue = 20 30 40 50            ; XP granted when killed at each level
  ExperienceRequired = 0 50 100 200        ; XP needed for each veteran level

End
```

### Basic Vehicle Unit

```ini
;------------------------------------------------------------------------------
Object MyCustomTank

  ; === IDENTITY ===
  Side = America
  EditorSorting = VEHICLE

  ; === CLASSIFICATION FLAGS ===
  KindOf = PRELOAD SELECTABLE CAN_ATTACK CAN_CAST_REFLECTIONS VEHICLE SCORE HUGE_VEHICLE

  ; === DISPLAY ===
  DisplayName = OBJECT:MyTank
  SelectPortrait = MyTankPortrait
  ButtonImage = MyTankButton

  ; === BUILD/COST ===
  BuildCost = 900
  BuildTime = 10.0
  Prerequisites
    Object = AmericaWarFactory
  End

  ; === STATS ===
  VisionRange = 200
  ShroudClearingRange = 300

  ; === GEOMETRY ===
  Geometry = BOX
  GeometryMajorRadius = 15.0
  GeometryMinorRadius = 10.0
  GeometryHeight = 10.0
  GeometryIsSmall = No

  ; === BODY ===
  Body = ActiveBody ModuleTag_Body
    MaxHealth = 400.0
    InitialHealth = 400.0

    ; Damage thresholds (percentage)
    DamagePercent1 = 50%                   ; Damaged state
    DamagePercent2 = 25%                   ; Really damaged state
  End

  ; === DRAW MODULE WITH TURRET ===
  Draw = W3DModelDraw ModuleTag_Draw

    DefaultModelConditionState
      Model = MyTank
      Turret = Turret                       ; Bone name for turret
      TurretPitch = TurretBarrel            ; Bone for barrel pitch
      WeaponFireFXBone = PRIMARY Muzzle
      WeaponMuzzleFlash = PRIMARY MuzzleFX
      WeaponLaunchBone = PRIMARY Muzzle
    End

    ; Track animations
    DefaultModelConditionState
      Model = MyTank
      IdleAnimation = MyTank.MyTankIdle 0 30
    End

    ModelConditionState = MOVING
      Model = MyTank
      Animation = MyTank.MyTankMove
      AnimationMode = LOOP
      ParticleSysBone = LeftTread TreadDust
      ParticleSysBone = RightTread TreadDust
    End

    ; Damaged state
    ModelConditionState = DAMAGED
      Model = MyTank_D
    End

    ; Destroyed/rubble state
    ModelConditionState = RUBBLE
      Model = MyTank_D2
    End

    ; Turret rotation settings
    TurretSettings
      TurretRate = 60                       ; Degrees per second
      TurretPitchRate = 60
      MinPitch = -5
      MaxPitch = 20
    End

  End

  ; === WEAPONS (with turret) ===
  WeaponSet
    Conditions = None
    Weapon = PRIMARY MyTankCannon
    AutoChooseSources = PRIMARY FROM_PLAYER FROM_SCRIPT FROM_AI
  End

  ; === ARMOR ===
  ArmorSet
    Conditions = None
    Armor = TankArmor
  End

  ; === LOCOMOTOR ===
  Locomotor = SET_NORMAL TankLocomotor

  ; === AI WITH TURRET ===
  Behavior = AIUpdateInterface ModuleTag_AI
    Turret
      TurretTurnRate = 60                   ; Must match Draw settings
      TurretPitchRate = 60
      NaturalTurretPitch = 0
      NaturalTurretAngle = 0
      FirePitch = 0
      MinPhysicalPitch = -5
      GroundUnitPitch = 0
      MinIdleScanAngle = -60
      MaxIdleScanAngle = 60
      MinIdleScanInterval = 2000
      MaxIdleScanInterval = 5000
      ControlledWeaponSlots = PRIMARY
    End
    AutoAcquireEnemiesWhenIdle = Yes
  End

  ; === EXPERIENCE ===
  Behavior = ExperienceUpdate ModuleTag_Experience
  End

  ExperienceValue = 50 75 100 150
  ExperienceRequired = 0 100 200 400

End
```

### Structure/Building Template

```ini
;------------------------------------------------------------------------------
Object MyCustomBuilding

  ; === IDENTITY ===
  Side = America
  EditorSorting = STRUCTURE

  ; === CLASSIFICATION ===
  KindOf = PRELOAD SELECTABLE STRUCTURE IMMOBILE SCORE FS_FACTORY

  ; === DISPLAY ===
  DisplayName = OBJECT:MyBuilding
  SelectPortrait = MyBuildingPortrait

  ; === BUILD/COST ===
  BuildCost = 2000
  BuildTime = 30.0
  Prerequisites
    Object = AmericaCommandCenter
  End

  ; === STATS ===
  VisionRange = 300

  ; === GEOMETRY ===
  Geometry = BOX
  GeometryMajorRadius = 50.0
  GeometryMinorRadius = 50.0
  GeometryHeight = 30.0
  GeometryIsSmall = No

  ; === BODY ===
  Body = StructureBody ModuleTag_Body
    MaxHealth = 2000.0
    InitialHealth = 2000.0
  End

  ; === DRAW ===
  Draw = W3DModelDraw ModuleTag_Draw
    DefaultModelConditionState
      Model = MyBuilding
    End

    ; Under construction
    ModelConditionState = UNDER_CONSTRUCTION
      Model = MyBuilding_UC
    End

    ModelConditionState = DAMAGED
      Model = MyBuilding_D
    End

    ModelConditionState = REALLYDAMAGED
      Model = MyBuilding_D
    End
  End

  ; === ARMOR ===
  ArmorSet
    Conditions = None
    Armor = StructureArmor
  End

  ; === PRODUCTION (if this building produces units) ===
  Behavior = QueueProductionExitUpdate ModuleTag_Production
    UnitCreatePoint = X:0.0 Y:50.0 Z:0.0
    NaturalRallyPoint = X:0.0 Y:100.0 Z:0.0
  End

  ; === POWER (optional) ===
  ; Behavior = PowerPlantUpdate ModuleTag_Power
  ;   RodsExtendTime = 1000
  ; End

End
```

---

## Weapon Templates

### Basic Projectile Weapon (Gun)

```ini
;------------------------------------------------------------------------------
Weapon MyInfantryGun

  ; === DAMAGE ===
  PrimaryDamage = 10.0
  PrimaryDamageRadius = 0.0                 ; 0 = single target
  SecondaryDamage = 0.0
  SecondaryDamageRadius = 0.0

  ; === DAMAGE TYPE ===
  DamageType = SMALL_ARMS                   ; See damage types below
  DeathType = NORMAL

  ; === RANGE ===
  AttackRange = 150.0
  MinimumAttackRange = 0.0

  ; === FIRING RATE ===
  DelayBetweenShots = 500                   ; Milliseconds between shots
  ClipSize = 30                             ; Shots before reload
  ClipReloadTime = 2000                     ; Reload time in ms
  AutoReload = Yes

  ; === ACCURACY ===
  ScatterRadius = 5.0                       ; Random scatter

  ; === TARGETING ===
  AntiGround = Yes
  AntiAirborne = No
  AntiSmallMissile = No

  ; === EFFECTS ===
  FireFX = FX_GunFire
  ; FireSound = MyGunFireSound

  ; === PROJECTILE (optional - instant hit if not specified) ===
  ; ProjectileObject = MyBulletProjectile
  ; WeaponSpeed = 999999.0                  ; Very fast = instant

End
```

### Area Effect Weapon (Explosion/Cannon)

```ini
;------------------------------------------------------------------------------
Weapon MyTankCannon

  ; === DAMAGE ===
  PrimaryDamage = 100.0
  PrimaryDamageRadius = 10.0                ; Area of effect
  SecondaryDamage = 50.0                    ; Reduced damage at edge
  SecondaryDamageRadius = 20.0

  ; === DAMAGE TYPE ===
  DamageType = EXPLOSION
  DeathType = EXPLODED

  ; === RANGE ===
  AttackRange = 300.0
  MinimumAttackRange = 10.0                 ; Can't fire too close

  ; === FIRING RATE ===
  DelayBetweenShots = 3000                  ; 3 seconds between shots
  ClipSize = 1
  ClipReloadTime = 3000
  PreAttackDelay = 500                      ; Aim time before firing
  PreAttackType = PER_SHOT

  ; === PROJECTILE ===
  ProjectileObject = MyCannonShell
  WeaponSpeed = 300.0                       ; Projectile speed

  ; === EFFECTS ===
  FireFX = FX_TankFire
  ProjectileDetonationFX = FX_TankExplosion

  ; === TARGETING ===
  AntiGround = Yes
  AntiAirborne = No

  ; === COLLISIONS ===
  ProjectileCollidesWith = ENEMIES STRUCTURES

End
```

### Multi-Barrel Weapon (Machine Gun with Multiple Hardpoints)

```ini
;------------------------------------------------------------------------------
Weapon MyDualMachineGun

  ; === DAMAGE ===
  PrimaryDamage = 5.0
  PrimaryDamageRadius = 0.0

  DamageType = SMALL_ARMS
  DeathType = NORMAL

  ; === RANGE ===
  AttackRange = 200.0

  ; === FIRING RATE ===
  DelayBetweenShots = 100                   ; Fast firing
  ClipSize = 100
  ClipReloadTime = 3000

  ; === MULTIPLE BARRELS ===
  ShotsPerBarrel = 1                        ; Shots before cycling to next barrel
  ; The model needs bones: MUZZLE01, MUZZLE02, etc.

  ; === EFFECTS ===
  FireFX = FX_MachineGunFire

  ; === CONTINUOUS FIRE BONUS ===
  ContinuousFireOneShotsNeeded = 10
  ContinuousFireTwoShotsNeeded = 20

End
```

### Missile/Rocket Weapon

```ini
;------------------------------------------------------------------------------
Weapon MyMissileLauncher

  ; === DAMAGE ===
  PrimaryDamage = 80.0
  PrimaryDamageRadius = 15.0
  SecondaryDamage = 40.0
  SecondaryDamageRadius = 30.0

  DamageType = EXPLOSION
  DeathType = EXPLODED

  ; === RANGE ===
  AttackRange = 400.0
  MinimumAttackRange = 50.0

  ; === FIRING RATE ===
  DelayBetweenShots = 5000
  ClipSize = 4                              ; 4-missile salvo
  ClipReloadTime = 8000

  ; === PROJECTILE ===
  ProjectileObject = MyMissile
  WeaponSpeed = 200.0

  ; === ANTI-AIR ===
  AntiGround = No
  AntiAirborne = Yes
  AntiSmallMissile = No

  ; === EFFECTS ===
  FireFX = FX_MissileLaunch
  ProjectileDetonationFX = FX_MissileExplosion
  FireOCL = OCL_MissileLaunchSmoke

End
```

### Laser Weapon

```ini
;------------------------------------------------------------------------------
Weapon MyLaserWeapon

  ; === DAMAGE ===
  PrimaryDamage = 30.0
  PrimaryDamageRadius = 0.0

  DamageType = LASER
  DeathType = LASERED

  ; === RANGE ===
  AttackRange = 250.0

  ; === FIRING RATE ===
  DelayBetweenShots = 200

  ; === LASER SPECIFIC ===
  LaserName = MyLaserBeam
  LaserBoneNamePrimary = Muzzle

  ; === CONTINUOUS DAMAGE ===
  ContinuousFireOneShotsNeeded = 5
  ContinuousFireTwoShotsNeeded = 10

  ; === EFFECTS ===
  FireFX = FX_LaserFire

End
```

### Damage Types Reference

```
SMALL_ARMS          - Bullets, small caliber
EXPLOSION           - Explosive damage
ARMOR_PIERCING      - Anti-vehicle rounds
FLAME               - Fire damage
LASER               - Laser beams
PARTICLE_BEAM       - Particle weapons
POISON              - Toxin/chemical
RADIATION           - Nuclear radiation
GATTLING            - Gattling gun
SNIPER              - Sniper rifles
INFANTRY_MISSILE    - Infantry-launched missiles
VEHICLE_MISSILE     - Vehicle-launched missiles
COMANCHE_VULCAN     - Comanche helicopter gun
KILLPILOT           - Kills pilot (jarmen kell)
CRUSH               - Crushing damage
SURRENDER           - Forces surrender
UNRESISTABLE        - Cannot be resisted
WATER               - Water cannon
DEPLOYED_MINE       - Deployed mine damage
STATUS              - Status effect only
```

---

## Hardpoints and Bones

### How Hardpoints Work

C&C Generals uses **bone-based positioning** in 3D models for:

- Weapon firing positions (muzzle flash, projectile spawn)
- Turret rotation pivots
- Effect spawn points
- Unit attachment points

### Standard Bone Naming Conventions

| Bone Name | Purpose |
|-----------|---------|
| `MUZZLE` or `MUZZLE01` | Primary weapon fire point |
| `MUZZLE02`, `MUZZLE03` | Additional barrels |
| `Turret` | Turret rotation pivot |
| `TurretBarrel` | Barrel pitch pivot |
| `YOURNAME01` | Custom bones (numbered) |

### Configuring Hardpoints in Draw Module

```ini
Draw = W3DModelDraw ModuleTag_Draw

  DefaultModelConditionState
    Model = MyUnit

    ; === WEAPON HARDPOINTS ===
    ; Format: WeaponFireFXBone = SLOT BoneName
    WeaponFireFXBone = PRIMARY MUZZLE01        ; Effects spawn here
    WeaponFireFXBone = SECONDARY MUZZLE02      ; Secondary weapon
    WeaponFireFXBone = TERTIARY MUZZLE03       ; Tertiary weapon

    ; Muzzle flash attachment
    WeaponMuzzleFlash = PRIMARY MuzzleFX01
    WeaponMuzzleFlash = SECONDARY MuzzleFX02

    ; Projectile launch position
    WeaponLaunchBone = PRIMARY MUZZLE01
    WeaponLaunchBone = SECONDARY MUZZLE02

    ; === TURRET BONES ===
    Turret = Turret                            ; Horizontal rotation
    TurretPitch = TurretBarrel                 ; Vertical pitch

    ; === PARTICLE EFFECT BONES ===
    ParticleSysBone = EngineBone ExhaustSmoke
    ParticleSysBone = DamageBone DamageFire

  End

End
```

### Multi-Barrel Configuration

For weapons that cycle through multiple barrels:

```ini
; In the WEAPON definition:
Weapon MyMultiBarrelGun
  ShotsPerBarrel = 1                          ; Fire from each barrel in sequence
  ; OR
  ShotsPerBarrel = 3                          ; Fire 3 shots from each barrel before switching
End

; In the DRAW module:
Draw = W3DModelDraw ModuleTag_Draw
  DefaultModelConditionState
    Model = MyGunship

    ; Multiple barrels - engine auto-cycles through these
    WeaponFireFXBone = PRIMARY MUZZLE01
    WeaponFireFXBone = PRIMARY MUZZLE02
    WeaponFireFXBone = PRIMARY MUZZLE03
    WeaponFireFXBone = PRIMARY MUZZLE04

    WeaponLaunchBone = PRIMARY MUZZLE01
    WeaponLaunchBone = PRIMARY MUZZLE02
    WeaponLaunchBone = PRIMARY MUZZLE03
    WeaponLaunchBone = PRIMARY MUZZLE04
  End
End
```

### Independent Turret Configuration

For units with multiple independent turrets:

```ini
; === AI with multiple turrets ===
Behavior = AIUpdateInterface ModuleTag_AI

  ; Primary turret
  Turret
    TurretTurnRate = 60
    TurretPitchRate = 60
    NaturalTurretPitch = 0
    NaturalTurretAngle = 0
    MinPhysicalPitch = -10
    GroundUnitPitch = 0
    ControlledWeaponSlots = PRIMARY          ; This turret fires PRIMARY weapon
  End

  ; Secondary turret
  Turret
    TurretTurnRate = 120                     ; Faster tracking
    TurretPitchRate = 120
    NaturalTurretPitch = 45                  ; Points up by default (anti-air)
    MinPhysicalPitch = 0
    ControlledWeaponSlots = SECONDARY        ; This turret fires SECONDARY weapon
  End

  AutoAcquireEnemiesWhenIdle = Yes
End

; === Draw module with dual turrets ===
Draw = W3DModelDraw ModuleTag_Draw
  DefaultModelConditionState
    Model = MyDualTurretUnit

    ; Primary turret
    Turret = Turret01
    TurretPitch = Barrel01
    WeaponFireFXBone = PRIMARY MUZZLE01
    WeaponLaunchBone = PRIMARY MUZZLE01

    ; Secondary turret (use Alt versions)
    AltTurret = Turret02
    AltTurretPitch = Barrel02
    WeaponFireFXBone = SECONDARY MUZZLE02
    WeaponLaunchBone = SECONDARY MUZZLE02
  End
End
```

---

## Module System

### Module Categories

| Category | Purpose | Examples |
|----------|---------|----------|
| **Body** | Health, damage states | ActiveBody, StructureBody, ImmortalBody |
| **Draw** | 3D rendering | W3DModelDraw, W3DScriptedModelDraw |
| **Behavior** | Game logic | AIUpdate, FireWeaponUpdate, StealthUpdate |
| **Contain** | Transport/garrison | TransportContain, GarrisonContain |
| **Update** | Per-frame logic | PhysicsUpdate, ExperienceUpdate |
| **Upgrade** | Unit upgrades | WeaponBonusUpgrade, ArmorUpgrade |
| **Create** | Object spawning | ObjectCreationList |
| **Die** | Death behavior | SlowDeathBehavior, CreateCrateDie |

### Common Modules

#### Body Modules

```ini
; Standard destroyable body
Body = ActiveBody ModuleTag_Body
  MaxHealth = 100.0
  InitialHealth = 100.0
  SubdualDamageCap = 100             ; For non-lethal damage
  SubdualDamageHealRate = 500
  SubdualDamageHealAmount = 50
End

; Structure body (for buildings)
Body = StructureBody ModuleTag_Body
  MaxHealth = 2000.0
  InitialHealth = 2000.0
End

; Immortal body (cannot be killed)
Body = ImmortalBody ModuleTag_Body
End

; Highlander body (regenerates to full health)
Body = HighlanderBody ModuleTag_Body
  MaxHealth = 500.0
  InitialHealth = 500.0
End
```

#### AI Update Modules

```ini
; Basic AI
Behavior = AIUpdateInterface ModuleTag_AI
  AutoAcquireEnemiesWhenIdle = Yes
  MoodAttackCheckRate = 500
End

; With turret
Behavior = AIUpdateInterface ModuleTag_AI
  Turret
    TurretTurnRate = 60
    TurretPitchRate = 60
    ControlledWeaponSlots = PRIMARY SECONDARY
  End
  AutoAcquireEnemiesWhenIdle = Yes
End

; Dozer AI (for construction units)
Behavior = DozerAIUpdate ModuleTag_DozerAI
  RepairHealthPercentPerSecond = 5%
  BoredTime = 20000
  BoredRange = 500.0
End
```

#### Stealth Module

```ini
Behavior = StealthUpdate ModuleTag_Stealth
  StealthDelay = 2000                  ; Time before going stealth
  MoveThresholdSpeed = 2%              ; Unstealth if moving faster
  StealthForbiddenConditions = FIRING_A FIRING_B FIRING_C
  InnateStealth = Yes                  ; Always stealthy
  RequiredUpgradeNames = Upgrade_CamouflageNetting  ; Or require upgrade
  OrderIdleEnemiesToAttackMeUponReveal = Yes
End
```

#### Transport/Contain Modules

```ini
; Transport (units enter/exit)
Behavior = TransportContain ModuleTag_Contain
  Slots = 8                            ; Capacity
  DamagePercentToUnits = 100%          ; Damage passed to passengers
  AllowInsideKindOf = INFANTRY
  ForbidInsideKindOf = VEHICLE AIRCRAFT
  PassengersAllowedToFire = No
  PassengersInTurret = No
  ExitDelay = 100
End

; Garrison (for buildings)
Behavior = GarrisonContain ModuleTag_Garrison
  Slots = 10
  DamagePercentToUnits = 25%
  AllowInsideKindOf = INFANTRY
  ImmuneToClearBuildingAttacks = No
  IsEnclosingContainer = Yes
End
```

#### Production Modules

```ini
; Unit production
Behavior = QueueProductionExitUpdate ModuleTag_Production
  UnitCreatePoint = X:0.0 Y:50.0 Z:0.0
  NaturalRallyPoint = X:0.0 Y:100.0 Z:0.0
  ExitDelay = 100
End

; Construction production (for command centers)
Behavior = SupplyCenterProductionExitUpdate ModuleTag_Production
  UnitCreatePoint = X:0.0 Y:0.0 Z:0.0
End
```

#### Death Modules

```ini
; Explode on death
Behavior = SlowDeathBehavior ModuleTag_Death
  DeathTypes = ALL
  SinkDelay = 3000
  SinkRate = 5.0
  DestructionDelay = 5000
  FX = FX_GenericUnitExplosion
  OCL = OCL_GenericUnitDebris
End

; Create crate on death
Behavior = CreateCrateDie ModuleTag_CrateDeath
  CrateData
    CrateName = SalvageCrate
  End
End
```

#### Special Abilities

```ini
; Self-healing
Behavior = AutoHealBehavior ModuleTag_AutoHeal
  HealingAmount = 5
  HealingDelay = 1000                  ; Heal every second
  StartHealingDelay = 5000             ; Wait 5 sec after damage
  TriggeredBy = Upgrade_SelfRepair     ; Optional: require upgrade
End

; Radar
Behavior = RadarUpdate ModuleTag_Radar
  RadarExtendTime = 1000
End

; Power plant
Behavior = PowerPlantUpdate ModuleTag_Power
  RodsExtendTime = 1000
End
```

---

## Complete Examples

### Example 1: Infantry with Anti-Air Missile

```ini
;------------------------------------------------------------------------------
; WEAPON DEFINITION
;------------------------------------------------------------------------------
Weapon MissileDefenderMissile

  PrimaryDamage = 100.0
  PrimaryDamageRadius = 5.0
  SecondaryDamage = 25.0
  SecondaryDamageRadius = 10.0

  DamageType = INFANTRY_MISSILE
  DeathType = EXPLODED

  AttackRange = 350.0
  MinimumAttackRange = 20.0

  DelayBetweenShots = 4000
  ClipSize = 1
  ClipReloadTime = 4000
  PreAttackDelay = 500
  PreAttackType = PER_SHOT

  ProjectileObject = MissileDefenderMissileProjectile
  WeaponSpeed = 250.0

  AntiGround = No
  AntiAirborne = Yes

  FireFX = FX_MissileDefenderWeapon
  ProjectileDetonationFX = FX_StingerMissileDetonation

End

;------------------------------------------------------------------------------
; PROJECTILE DEFINITION
;------------------------------------------------------------------------------
Object MissileDefenderMissileProjectile

  KindOf = PROJECTILE SMALL_MISSILE

  Body = ActiveBody ModuleTag_Body
    MaxHealth = 1.0
    InitialHealth = 1.0
  End

  Draw = W3DModelDraw ModuleTag_Draw
    DefaultModelConditionState
      Model = PMStinger_Msl
      ParticleSysBone = YOURNAME01 StingerMissileExhaust
    End
  End

  Behavior = MissileAIUpdate ModuleTag_AI
    TryToFollowTarget = Yes
    FuelLifetime = 5000
    InitialVelocityPercent = 100%
    IgnitionDelay = 0
    DistanceToTravelBeforeTurning = 0
    DistanceToTargetBeforeDiving = 100
  End

  Behavior = PhysicsBehavior ModuleTag_Physics
    Mass = 1.0
  End

End

;------------------------------------------------------------------------------
; UNIT DEFINITION
;------------------------------------------------------------------------------
Object AmericaMissileDefender

  Side = America
  EditorSorting = INFANTRY

  KindOf = PRELOAD SELECTABLE CAN_ATTACK CAN_CAST_REFLECTIONS INFANTRY SCORE

  DisplayName = OBJECT:MissileDefender

  BuildCost = 300
  BuildTime = 5.0
  Prerequisites
    Object = AmericaBarracks
  End

  VisionRange = 200
  ShroudClearingRange = 300

  Geometry = CYLINDER
  GeometryMajorRadius = 7.0
  GeometryMinorRadius = 7.0
  GeometryHeight = 12.0
  GeometryIsSmall = Yes

  Body = ActiveBody ModuleTag_Body
    MaxHealth = 120.0
    InitialHealth = 120.0
  End

  Draw = W3DModelDraw ModuleTag_Draw
    DefaultModelConditionState
      Model = AIMissileDefender
      WeaponFireFXBone = PRIMARY Muzzle
      WeaponLaunchBone = PRIMARY Muzzle
    End

    ModelConditionState = FIRING_A
      Model = AIMissileDefender
      Animation = AIMissileDefender.AIMissileDefenderFire
      AnimationMode = ONCE
    End
  End

  WeaponSet
    Conditions = None
    Weapon = PRIMARY MissileDefenderMissile
  End

  ArmorSet
    Conditions = None
    Armor = InfantryArmor
  End

  Locomotor = SET_NORMAL InfantryLocomotor

  Behavior = AIUpdateInterface ModuleTag_AI
    AutoAcquireEnemiesWhenIdle = Yes
  End

  Behavior = ExperienceUpdate ModuleTag_Experience
  End

  ExperienceValue = 20 30 40 50
  ExperienceRequired = 0 50 100 200

End
```

### Example 2: Tank with Dual Weapons

```ini
;------------------------------------------------------------------------------
; MAIN CANNON
;------------------------------------------------------------------------------
Weapon PaladinTankCannon

  PrimaryDamage = 100.0
  PrimaryDamageRadius = 10.0
  SecondaryDamage = 50.0
  SecondaryDamageRadius = 20.0

  DamageType = ARMOR_PIERCING
  DeathType = EXPLODED

  AttackRange = 300.0
  MinimumAttackRange = 10.0

  DelayBetweenShots = 3500
  ClipSize = 1
  ClipReloadTime = 3500
  PreAttackDelay = 200

  ProjectileObject = TankShell
  WeaponSpeed = 400.0

  AntiGround = Yes
  AntiAirborne = No

  FireFX = FX_TankCannonFire
  ProjectileDetonationFX = FX_TankShellDetonation

End

;------------------------------------------------------------------------------
; ANTI-MISSILE LASER
;------------------------------------------------------------------------------
Weapon PaladinPointDefenseLaser

  PrimaryDamage = 50.0
  PrimaryDamageRadius = 0.0

  DamageType = LASER
  DeathType = LASERED

  AttackRange = 150.0

  DelayBetweenShots = 100

  AntiGround = No
  AntiAirborne = No
  AntiSmallMissile = Yes             ; Targets incoming missiles!

  LaserName = PaladinPointDefenseLaserBeam

  FireFX = FX_PointDefenseLaser

End

;------------------------------------------------------------------------------
; UNIT DEFINITION
;------------------------------------------------------------------------------
Object AmericaPaladinTank

  Side = America
  EditorSorting = VEHICLE

  KindOf = PRELOAD SELECTABLE CAN_ATTACK CAN_CAST_REFLECTIONS VEHICLE SCORE

  DisplayName = OBJECT:PaladinTank

  BuildCost = 1100
  BuildTime = 12.0
  Prerequisites
    Object = AmericaWarFactory
    Object = AmericaStrategyCenter
  End

  VisionRange = 250
  ShroudClearingRange = 350

  Geometry = BOX
  GeometryMajorRadius = 18.0
  GeometryMinorRadius = 11.0
  GeometryHeight = 10.0

  Body = ActiveBody ModuleTag_Body
    MaxHealth = 550.0
    InitialHealth = 550.0
  End

  Draw = W3DModelDraw ModuleTag_Draw

    DefaultModelConditionState
      Model = AVPaladin

      ; Main turret
      Turret = TURRET01
      TurretPitch = TURRETBARREL
      WeaponFireFXBone = PRIMARY MUZZLE01
      WeaponMuzzleFlash = PRIMARY MuzzleFX01
      WeaponLaunchBone = PRIMARY MUZZLE01

      ; Point defense laser turret
      AltTurret = TURRET02
      WeaponFireFXBone = SECONDARY LASERMUZZLE
      WeaponLaunchBone = SECONDARY LASERMUZZLE
    End

    ModelConditionState = MOVING
      Model = AVPaladin
      ParticleSysBone = YOURNAME01 TankDust
    End

    ModelConditionState = DAMAGED
      Model = AVPaladin_D
    End

  End

  ; === PRIMARY WEAPON (Cannon) ===
  WeaponSet
    Conditions = None
    Weapon = PRIMARY PaladinTankCannon
    Weapon = SECONDARY PaladinPointDefenseLaser
    AutoChooseSources = PRIMARY FROM_PLAYER FROM_SCRIPT FROM_AI
    AutoChooseSources = SECONDARY FROM_AI NONE        ; AI auto-uses point defense
  End

  ArmorSet
    Conditions = None
    Armor = TankArmor
  End

  Locomotor = SET_NORMAL TankLocomotor

  ; === AI WITH DUAL TURRETS ===
  Behavior = AIUpdateInterface ModuleTag_AI

    ; Main cannon turret
    Turret
      TurretTurnRate = 60
      TurretPitchRate = 60
      NaturalTurretPitch = 0
      MinPhysicalPitch = -5
      ControlledWeaponSlots = PRIMARY
    End

    ; Point defense laser turret (auto-tracks missiles)
    Turret
      TurretTurnRate = 180               ; Fast tracking
      TurretPitchRate = 180
      NaturalTurretPitch = 0
      AllowsPitch = No
      ControlledWeaponSlots = SECONDARY
    End

    AutoAcquireEnemiesWhenIdle = Yes
  End

  Behavior = ExperienceUpdate ModuleTag_Experience
  End

  ExperienceValue = 75 100 125 175
  ExperienceRequired = 0 150 300 600

End
```

### Example 3: Aircraft with Bombs and Missiles

```ini
;------------------------------------------------------------------------------
; AIR-TO-GROUND BOMB
;------------------------------------------------------------------------------
Weapon RaptorBomb

  PrimaryDamage = 200.0
  PrimaryDamageRadius = 30.0
  SecondaryDamage = 100.0
  SecondaryDamageRadius = 50.0

  DamageType = EXPLOSION
  DeathType = EXPLODED

  AttackRange = 200.0

  DelayBetweenShots = 500
  ClipSize = 2
  ClipReloadTime = 0                   ; Return to base to reload
  AutoReload = No
  ReloadType = RETURN_TO_BASE

  ProjectileObject = RaptorBombProjectile
  WeaponSpeed = 100.0

  AntiGround = Yes
  AntiAirborne = No

  FireFX = FX_JetBombDrop
  ProjectileDetonationFX = FX_JetBombDetonation

End

;------------------------------------------------------------------------------
; AIR-TO-AIR MISSILE
;------------------------------------------------------------------------------
Weapon RaptorMissile

  PrimaryDamage = 150.0
  PrimaryDamageRadius = 5.0

  DamageType = VEHICLE_MISSILE
  DeathType = EXPLODED

  AttackRange = 350.0

  DelayBetweenShots = 1000
  ClipSize = 4
  ClipReloadTime = 0
  AutoReload = No
  ReloadType = RETURN_TO_BASE

  ProjectileObject = RaptorMissileProjectile
  WeaponSpeed = 300.0

  AntiGround = No
  AntiAirborne = Yes

  FireFX = FX_JetMissileLaunch
  ProjectileDetonationFX = FX_JetMissileDetonation

End

;------------------------------------------------------------------------------
; AIRCRAFT DEFINITION
;------------------------------------------------------------------------------
Object AmericaRaptor

  Side = America
  EditorSorting = VEHICLE

  KindOf = PRELOAD SELECTABLE CAN_ATTACK CAN_CAST_REFLECTIONS VEHICLE AIRCRAFT SCORE

  DisplayName = OBJECT:Raptor

  BuildCost = 1400
  BuildTime = 15.0
  Prerequisites
    Object = AmericaAirfield
  End

  VisionRange = 400
  ShroudClearingRange = 500

  Geometry = BOX
  GeometryMajorRadius = 20.0
  GeometryMinorRadius = 8.0
  GeometryHeight = 8.0

  Body = ActiveBody ModuleTag_Body
    MaxHealth = 200.0
    InitialHealth = 200.0
  End

  Draw = W3DModelDraw ModuleTag_Draw

    DefaultModelConditionState
      Model = AVRaptor

      ; Bomb hardpoints (under wings)
      WeaponFireFXBone = PRIMARY YOURNAME01
      WeaponFireFXBone = PRIMARY YOURNAME02
      WeaponLaunchBone = PRIMARY YOURNAME01
      WeaponLaunchBone = PRIMARY YOURNAME02

      ; Missile hardpoints
      WeaponFireFXBone = SECONDARY YOURNAME03
      WeaponFireFXBone = SECONDARY YOURNAME04
      WeaponFireFXBone = SECONDARY YOURNAME05
      WeaponFireFXBone = SECONDARY YOURNAME06
      WeaponLaunchBone = SECONDARY YOURNAME03
      WeaponLaunchBone = SECONDARY YOURNAME04
      WeaponLaunchBone = SECONDARY YOURNAME05
      WeaponLaunchBone = SECONDARY YOURNAME06

      ; Engine effects
      ParticleSysBone = Engine01 JetExhaust
      ParticleSysBone = Engine02 JetExhaust
    End

    ModelConditionState = DAMAGED
      Model = AVRaptor_D
    End

  End

  WeaponSet
    Conditions = None
    Weapon = PRIMARY RaptorBomb
    Weapon = SECONDARY RaptorMissile
    PreferredAgainst = PRIMARY STRUCTURE VEHICLE
    PreferredAgainst = SECONDARY AIRCRAFT
    AutoChooseSources = PRIMARY FROM_PLAYER FROM_SCRIPT FROM_AI
    AutoChooseSources = SECONDARY FROM_PLAYER FROM_SCRIPT FROM_AI
  End

  ArmorSet
    Conditions = None
    Armor = AirplaneArmor
  End

  Locomotor = SET_NORMAL JetLocomotor

  Behavior = JetAIUpdate ModuleTag_AI
    AutoAcquireEnemiesWhenIdle = Yes
  End

  Behavior = JetSlowDeathBehavior ModuleTag_Death
    FXOnGroundDeath = FX_JetGroundDeath
    OCLOnGroundDeath = OCL_JetGroundDeath
  End

  Behavior = ExperienceUpdate ModuleTag_Experience
  End

  ExperienceValue = 100 150 200 250
  ExperienceRequired = 0 200 400 800

End
```

---

## Quick Reference

### KindOf Flags (Common)

```
PRELOAD                  - Preload assets
SELECTABLE               - Can be selected
CAN_ATTACK               - Can attack
IMMOBILE                 - Cannot move
INFANTRY                 - Infantry unit
VEHICLE                  - Vehicle unit
AIRCRAFT                 - Aircraft (flies)
STRUCTURE                - Building
PROJECTILE               - Projectile object
SCORE                    - Counts for score
HUGE_VEHICLE             - Large vehicle (Overlord, etc.)
TRANSPORT                - Can transport units
DOZER                    - Construction vehicle
DRONE                    - Drone unit
STEALTH_GARRISON         - Hidden in garrison
```

### Weapon Slots

```
PRIMARY                  - Main weapon (slot 0)
SECONDARY                - Secondary weapon (slot 1)
TERTIARY                 - Third weapon (slot 2)
```

### Armor Types (Built-in)

```
InfantryArmor
TankArmor
AirplaneArmor
HelicopterArmor
StructureArmor
HazmatArmor
CounterMeasuresArmor
```

### Locomotor Types (Built-in)

```
InfantryLocomotor
TankLocomotor
WheelLocomotor
HoverLocomotor
JetLocomotor
HelicopterLocomotor
```

---

## File Organization

For mods, organize your INI files:

```
MyMod/
  Data/
    INI/
      Object/
        MyUnits.ini          ; Unit definitions
        MyBuildings.ini      ; Structure definitions
      Weapon/
        MyWeapons.ini        ; Weapon definitions
      Upgrade/
        MyUpgrades.ini       ; Upgrade definitions
      FXList.ini             ; Visual effects
      Audio.ini              ; Sound definitions
    Art/
      W3D/
        MyModels.w3d         ; 3D models
      Textures/
        MyTextures.tga       ; Textures
```

---

## Additional Resources

- **Steam Workshop**: Share and download mods
  - Generals: https://steamcommunity.com/workshop/browse/?appid=2229870
  - Zero Hour: https://steamcommunity.com/workshop/browse/?appid=2732960

- **Source Code Reference**:
  - INI Parsing: `Generals/Code/GameEngine/Source/Common/INI/`
  - Weapon System: `Generals/Code/GameEngine/Include/GameLogic/Weapon.h`
  - Object System: `Generals/Code/GameEngine/Include/GameLogic/Object.h`
  - Module System: `Generals/Code/GameEngine/Include/GameLogic/Module/`

---

*This guide was created for the C&C Generals Zero Hour open source release under GPL v3.*
