# 三人称アクションRPGの戦闘システム

[한국어](./README.md) · **日本語** · [English](./README.en.md)

**個人学習 · 2025年9月〜11月 · Unreal Engine 5 / C++ / Gameplay Ability System**

講座に沿って完成させた戦闘システムです。複数の敵を相手にしたときのロックオン切り替えと、武器が命中してから体力ゲージが更新されるまでの処理の分担を重点的に学びました。

[戦闘デモ MP4](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28DEMO%29.mp4) · [戦闘システムの解説 PDF](./%E6%88%A6%E9%97%98%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%28%E8%AA%AC%E6%98%8E%E8%B3%87%E6%96%99%29.pdf) · [C++の実装](./Source/ARPGProject/Private)

## 右に切り替えると、どの敵が選ばれるか

1. [ボックストレース](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L108-L162)で候補を集め、最初はプレイヤーに最も近い対象を選びます。
2. プレイヤーから現在のターゲットへ向かうベクトルと、各候補へ向かうベクトルの[外積](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L164-L198)を求めます。Z成分が正なら右、それ以外は左の候補に振り分けます。
3. [入力した方向の候補](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L82-L105)から、プレイヤーに最も近い対象を選びます。回避やガード中は[ロックオンによる自動回転](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/Abilities/HeroGameplayAbility_TargetLock.cpp#L45-L79)を一時停止します。

現在のターゲットを基準に左右を分けるため、同じ側に敵が2体いる場合は、画面上で隣に見える敵よりもプレイヤーに近い敵が選ばれることがあります。

## 一振りで同じ敵に何度も当たる場合

| 処理 | コードの見どころ |
| --- | --- |
| 武器の当たり判定 | [WarriorWeaponBase](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Items/Weapons/WarriorWeaponBase.cpp#L23-L58)でコリジョンへの出入りを検出します。 |
| 多重ヒットの防止 | [HeroCombatComponent](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/HeroCombatComponent.cpp#L26-L50)で命中済みの対象を除外し、新しい対象に対して近接ヒットとヒットストップのイベントを送ります。[判定を閉じるとき](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Components/Combat/PawnCombatComponent.cpp#L51-L72)に一覧をクリアします。 |
| ダメージ計算 | [GEExcCalc_DamageTaken](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/GEExcCalc/GEExcCalc_DamageTaken.cpp#L38-L108)でコンボ補正後の基礎ダメージに攻撃力を掛け、防御力で割ります。 |
| ステータスとUI | [WarriorAttributeSet](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/Abilitysystem/WarriorAttributeSet.cpp#L24-L83)でHPとRageを範囲内に収め、比率をUIに通知します。HPが尽きると死亡タグを付与します。 |

[ガードの方向判定](https://github.com/SEOJUNSEOK5774/ARPG_Project/blob/59ac0df57d3067800ab62e01f184e057048a86d2/Source/ARPGProject/Private/WarriorFunctionLibrary.cpp#L131-L140)には、攻撃側と防御側の前方ベクトルの内積を使います。現在の条件は `dot < -0.1` です。

## 公開範囲と今後の課題

C++ソース、デモ動画、解説資料を公開しています。実行には元の `.uproject`、設定ファイル、Blueprint、アニメーションアセットが必要です。プレビューが表示されない場合はMP4をダウンロードしてください。

今後は防御力が0の場合の処理を見直し、候補がターゲットと同一直線上に並んだときの選択動作を検証します。

---

[SEO JUNSEOK](https://github.com/SEOJUNSEOK5774)　/　[THE EXPLORER](https://github.com/SEOJUNSEOK5774/The_Explorer/blob/main/README.ja.md) · [Project Activity Visualizer](https://github.com/SEOJUNSEOK5774/Project-Activity-Visualizer/blob/main/README.ja.md) · [Tesla LSTM](https://github.com/SEOJUNSEOK5774/tesla_lstm_forecast/blob/main/README.ja.md)
