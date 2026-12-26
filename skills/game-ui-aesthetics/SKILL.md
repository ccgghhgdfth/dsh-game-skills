---
name: game-ui-aesthetics
description: Design and review game-specific UI — HUD, skill bars, inventory, character stats, minimap, combat interfaces, menu hierarchy and mobile touch layouts. Use when working on any in-game screen, HUD readability, skill cooldown feedback, loot/inventory density, battle UI clutter, or mobile game visual comfort. This is distinct from ui-ux-pro-max (web/mobile/desktop app UI) and focuses on diegetic/gameplay-facing screens under motion and time pressure.
---

# Game UI Aesthetics

Game UI differs from app UI: it is read while moving, under threat, at a glance, often over a busy scene. The job is fast comprehension without hiding the game.

## Relationship to other skills

- `ui-ux-pro-max`: web/mobile/desktop app UI patterns, typography, palettes. Use it for menus and non-gameplay screens' general craft.
- `game-visual-review`: whole-frame scoring and evidence rules. Use it when auditing a screenshot.
- `game-ui-aesthetics` (this skill): the **gameplay-facing** layer — HUD, combat, inventory, skills, map, mobile comfort. Run all three when appropriate; do not duplicate their work.

## Core rules

1. **UI serves the simulation** — every element must answer "what decision does this help the player make?". Information that does not change a decision is clutter.
2. **Layer by urgency** — health / imminent threat / cooldowns are top priority; resources and score are secondary; lore / flavour is lowest and hidden by default.
3. **Contrast over the actual scene** — a HUD must be readable over the brightest and darkest gameplay frames. Use backing panels, outlines or value separation; verify against real frames, not a flat background.
4. **Economy of colour** — reuse the game's locked palette. Reserve one accent for interactable/urgent; never colour-code more than the player can remember.
5. **Motion is information** — cooldown sweep, damage flash, pickup pop must mean something specific and be readable at game speed; no decorative animation that competes with threats.
6. **Touch and reach** — on mobile, interactive targets ≥44px, safe areas respected, Thumb-zone placement for frequent actions, no critical info below fold.

## Screen playbooks

| Screen | Must show | Common defect |
|---|---|---|
| HUD | HP, key resource, immediate objective, cooldowns | too many permanent bars; small text over busy scene |
| Skill bar | cooldown state, ready affordance, key binding | icon-only without readable timer |
| Inventory | category, stack count, rarity (shape+value, not colour alone) | grid overload, tiny labels |
| Character stats | derived values with source, no raw dump | wall of numbers |
| Minimap | player, objective, reachable geometry | opaque overlay hiding play area |
| Combat | threat direction, hit confirmation, target state | VFX hides the enemy being hit |
| Menu hierarchy | ≤3 levels to any frequent action | nested dead-ends |
| Mobile | safe area, thumb reach, pause/avoid accidental taps | desktop layout shrunk down |

## Review workflow

1. Capture real gameplay frames (not a mockup).
2. For each visible UI element, state the decision it supports; flag non-decorative clutter.
3. Check contrast against brightest/darkest frame; check font size at native resolution.
4. Check cooldown/feedback clarity in motion; if only a still frame is available, mark dynamic checks `UNVERIFIED`.
5. Check touch targets and safe areas for mobile.
6. Output findings with location, severity, and a concrete fix — never a generic "improve UX".

## Output

Use `game-visual-review`'s D (UI/HUD) dimension anchors when scoring. Keep subjective taste separate from locatable defects. Mark engine-specific or dynamic claims unverified when the evidence is a static screenshot.
