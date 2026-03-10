# 🎮 GAME DESIGN DOCUMENT — "Resonance Towers"

---

## 1. **GAME OVERVIEW**

- **Genre:** Roguelike Tower Defense with Gacha & Progression
- **Platform:** PC (fullscreen pixel art)
- **Core Loop:** Select towers → Place on path → Defend against waves → Survive all waves → Unlock new towers → Repeat with permanent progression
- **Target Audience:** Casual to mid-core strategy players who enjoy roguelikes, tower defense, and gacha mechanics

---

## 2. **GOALS & PLAYER MOTIVATION**

- **Short-term:** Survive all waves and defeat each run's boss enemy
- **Mid-term:** Unlock new tower types through gacha
- **Long-term:** Complete permanent meta-progression unlocks
- **Core Loop:** Each run feels different; progression is always rewarding (even on loss)
- **Synergy Discovery:** Find powerful tower combinations and synergies
- **Strategic Depth:** Master tower placement and upgrade choices

---

## 3. **CORE SYSTEMS**

### 3.1. **TOWERS (Gacha-Collectible Units)**

**Roster Size:** 8 towers at MVP (expandable to 12-15 later)

**Tower Structure:**
Each tower has:
- **Basic Attack** (auto-attack, no cooldown, always on)
- **1 Active Skill** (player-triggered, costs energy/cooldown, powerful effect)
- **1 Passive Ability** (always active, provides synergies/buffs)
- **Element Type** (Fire, Ice, Nature, Light, Dark)
- **Stats:** Damage, Range, Attack Speed, Cost (how much money to place)

### 3.2. **ENEMIES**

**Enemy Types:** 5-7 at MVP
- Slime (Basic)
- Runner (Fast)
- Tank (Tanky)
- Flying Unit (Evasive)
- Spitter (Special)
- Elemental Variant (Resistant)
- Boss Enemy (Final Wave)

### 3.3. **COMBAT & WAVE SYSTEM**

**Energy System:**
- **Max Energy:** 10 per wave
- **Regen:** +2 energy per turn
- **Skill Cost:** 2-3 energy per active skill

**Waves:** 10-12 waves per run, escalating difficulty

### 3.4. **MAP STRUCTURE**

**Maps:** 1-2 base maps + randomized modifiers
- Forest Path
- Dark Cave/Dungeon

### 3.5. **GACHA & COLLECTION**

**Currency:** "Solaris" earned per run

**Gacha System:**
- Single Pull: 100 Solaris
- 10-Pull: 1000 Solaries
- Pity System: Every 50 pulls without new tower → guaranteed new tower

### 3.6. **PROGRESSION & PERMANENT UPGRADES**

**Tower Unlocks:**
- Start with 3 free towers
- Unlock new towers through gacha

**Permanent Upgrades:**
- "+5% Tower Damage"
- "+10% HP Pool"
- "+2 Starting Energy"
- "Faster Cooldown Recovery"

**Difficulty Tiers:**
- Normal, Hard, Nightmare

### 3.7. **UI/UX**

Main Menu, Run Selection, Wave Screen, Between-Wave Upgrades, End-of-Run Screen

---

## 4. **MECHANICS (BALANCE PRINCIPLES)**

- No single tower is overpowered
- Each tower has a role (DPS, support, control, summon)
- Synergies matter (element combos, passive stacking)
- Energy is limited (forces skill usage decisions)
- Every run earns currency (satisfying even on loss)

---

## 5. **FEATURES TO CONSIDER LATER (NOT MVP)**

- Daily/Weekly challenges with unique modifiers
- Leaderboards (most waves survived)
- Cosmetic skins for towers
- Co-op waves (2-player)
- Custom map editor
- Endless mode (infinite waves)

---

## 6. **ART, AUDIO, AND TECHNICAL**

### 6.1. **ART STYLE**
- Pixel art (64x64 base resolution)
- Simple tower sprites (1 idle pose per tower, no animation)
- Enemy sprites (walking sprites, simple designs)
- Particle effects for skill activations
- Minimal backgrounds (tiled, reusable)

### 6.2. **AUDIO**
- Tower attack sounds
- Skill activation sounds
- Enemy hit/death sounds
- Background music loop

### 6.3. **TECH STACK**
- Engine: Godot 4.4.1
- Language: GDScript
- Platform: PC (Windows)

---

## 7. **WHY IT WILL WORK**

✅ Minimal animations (towers don't move, enemies walk on path)
✅ Pixel art friendly (simple, scalable design)
✅ Roguelike ensures replayability (each run is different)
✅ Gacha keeps players engaged (collect new towers)
✅ Strategic depth (tower synergies, skill timing)
✅ Solo dev feasible (tight but doable scope)

---

## 8. **MVP SCOPING (486 Hours)**

- 8 unique towers with abilities & passives
- 5-7 enemy types with boss variants
- 1-2 maps with modifiers
- 10-12 wave system with difficulty scaling
- Gacha system (pulls, collection, duplicates)
- Energy system (skill management)
- Permanent progression (upgrades, unlocks)
- Pixel art assets (towers, enemies, UI)
- Particle effects & VFX
- Menu system
- Audio (SFX + 1 music track)

---
