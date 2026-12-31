# 3인칭 액션 RPG 전투 시스템

**한국어** · [日本語](./README.ja.md) · [English](./README.en.md)

**개인 학습 프로젝트 · 2025.09–11 · Unreal Engine 5 / C++ / Gameplay Ability System**

강의를 따라 완성한 전투 시스템입니다. 여러 적을 상대할 때의 록온 전환과, 무기가 적에게 닿은 순간부터 체력 UI가 바뀌기까지 데이터가 전달되는 과정을 중점적으로 학습했습니다.

[전투 데모 MP4](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28DEMO%29.mp4) · [전투 시스템 설명 PDF](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28%E8%AA%AC%E6%98%8E%E8%B3%87%E6%96%99%29.pdf) · [C++ 구현](./Source/ARPGProject/Private)

## 오른쪽으로 전환하면 어떤 적이 선택될까?

1. [박스 트레이스](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L108-L162)로 후보를 모아 처음에는 플레이어와 가장 가까운 대상을 선택합니다.
2. 플레이어에서 현재 표적과 각 후보로 향하는 두 방향 벡터의 [외적](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L164-L198)을 구합니다. 결과의 Z 성분이 양수면 오른쪽, 그 밖에는 왼쪽 후보에 넣습니다.
3. [입력한 방향의 후보 중](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L82-L105) 플레이어와 가장 가까운 대상을 선택합니다. 구르거나 가드하는 동안은 [록온에 의한 자동 회전](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L45-L79)을 잠시 멈춥니다.

이 방식은 현재 표적을 기준으로 좌우를 구분합니다. 같은 방향에 적이 둘이라면 화면에서 표적 바로 옆에 있는 적보다 플레이어와 가까운 적이 먼저 선택될 수 있습니다.

## 한 번 휘두른 무기가 같은 적에게 여러 번 닿는 경우

| 처리 단계 | 코드에서 확인할 부분 |
| --- | --- |
| 무기 충돌 | [WarriorWeaponBase](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Items/Weapons/WarriorWeaponBase.cpp#L23-L58)에서 충돌 영역에 들어오거나 나간 액터를 감지합니다. |
| 중복 피격 방지 | [HeroCombatComponent](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/HeroCombatComponent.cpp#L26-L50)는 이미 적중한 액터를 건너뛰고, 새 대상에 대해 근접 타격과 히트 스톱 이벤트를 보냅니다. [충돌 판정을 끌 때](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/PawnCombatComponent.cpp#L51-L72) 목록을 비워 다음 공격을 준비합니다. |
| 피해 계산 | [GEExcCalc_DamageTaken](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/GEExcCalc/GEExcCalc_DamageTaken.cpp#L38-L108)에서 콤보 보정을 적용한 기본 피해량에 공격력을 곱하고 방어력으로 나눕니다. |
| 상태와 UI | [WarriorAttributeSet](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/WarriorAttributeSet.cpp#L24-L83)에서 HP와 분노 수치의 범위를 제한하고, 변경된 비율을 UI에 전달합니다. HP가 소진되면 사망 태그를 추가합니다. |

[가드 방향 판정](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/WarriorFunctionLibrary.cpp#L131-L140)에서는 공격자와 방어자가 바라보는 방향의 내적을 사용합니다. 현재 기준은 `dot < -0.1`입니다.

## 공개 범위와 개선 과제

이 저장소에는 C++ 소스, 데모 영상, 설명 자료가 있습니다. 실행하려면 원본 프로젝트의 `.uproject`, 설정, 블루프린트와 애니메이션 에셋이 필요합니다. 영상 미리보기가 열리지 않으면 MP4 파일을 내려받아 볼 수 있습니다.

다음 개선 과제는 방어력이 0인 경우의 처리와, 같은 직선 위에 있는 후보를 좌우 어느 쪽으로 분류할지에 대한 테스트입니다.

---

[SEO JUNSEOK](https://github.com/SEOJUNSEOK5774)　/　[THE EXPLORER](https://github.com/SEOJUNSEOK5774/The_Explorer) · [Project Activity Visualizer](https://github.com/SEOJUNSEOK5774/Project-Activity-Visualizer) · [Tesla LSTM](https://github.com/SEOJUNSEOK5774/tesla_lstm_forecast)
