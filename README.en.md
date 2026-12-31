# Third-person action RPG combat

[한국어](./README.md) · [日本語](./README.ja.md) · **English**

**Individual coursework · September–November 2025 · Unreal Engine 5 / C++ / Gameplay Ability System**

I built this combat prototype by following a course. I focused on how a player switches between several enemies and how a weapon overlap becomes a change on the health bar.

[Combat demo · MP4](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28DEMO%29.mp4) · [Technical notes · PDF](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28%E8%AA%AC%E6%98%8E%E8%B3%87%E6%96%99%29.pdf) · [C++ source](./Source/ARPGProject/Private)

## Which enemy does a right input select?

1. A [box trace](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L108-L162) collects candidates. The initial lock selects the actor nearest to the player.
2. The switch logic takes the [cross product](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L164-L198) of two directions from the player, one toward the current target and one toward each candidate. A positive Z component places a candidate on the right. All remaining candidates go on the left.
3. The ability chooses the nearest actor to the player [on the requested side](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L82-L105). [Automatic rotation](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L45-L79) pauses while the player rolls or blocks.

This makes the current target the dividing line. When two enemies are on the same side, the one closer to the player can win even if the other looks closer to the current target on screen.

## What happens if a swing touches the same enemy twice?

| Stage | What to look for |
| --- | --- |
| Weapon contact | [WarriorWeaponBase](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Items/Weapons/WarriorWeaponBase.cpp#L23-L58) detects actors entering and leaving the weapon’s collision volume. |
| Duplicate hits | [HeroCombatComponent](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/HeroCombatComponent.cpp#L26-L50) skips actors already hit within the active window and sends melee-hit and hit-pause events for new targets. [Disabling collision](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/PawnCombatComponent.cpp#L51-L72) clears the list for the next attack. |
| Damage | [GEExcCalc_DamageTaken](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/GEExcCalc/GEExcCalc_DamageTaken.cpp#L38-L108) multiplies combo-adjusted base damage by attack power and divides by defense. |
| Attributes and UI | [WarriorAttributeSet](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/WarriorAttributeSet.cpp#L24-L83) clamps HP and rage, broadcasts the updated ratios to the UI and adds the death tag when HP runs out. |

The [block direction check](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/WarriorFunctionLibrary.cpp#L131-L140) takes the dot product of the attacker’s and defender’s forward vectors. The current threshold is `dot < -0.1`.

## Scope and next steps

This repository contains the C++ source, a demo and technical notes. The playable project also needs the original `.uproject`, configuration, Blueprints and animation assets. Download the MP4 if the preview is unavailable.

Two cases worth testing next are a defender with zero defense and a candidate exactly in line with the current target.

---

[SEO JUNSEOK](https://github.com/SEOJUNSEOK5774)　/　[THE EXPLORER](https://github.com/SEOJUNSEOK5774/The_Explorer/blob/main/README.en.md) · [Project Activity Visualizer](https://github.com/SEOJUNSEOK5774/Project-Activity-Visualizer/blob/main/README.en.md) · [Tesla LSTM](https://github.com/SEOJUNSEOK5774/tesla_lstm_forecast/blob/main/README.en.md)
