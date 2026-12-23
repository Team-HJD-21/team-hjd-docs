---
title: 전장 공간 입력
---

# 전장 공간 입력

**기준:** main `789f5b44` · **영역:** 김진태 · **원본:** `Assets/PoC/Spaceship/Scripts/MutiScene/`, `Assets/PoC/Core/Contracts/IBattlefieldTurretInputSource.cs`, `IBattlefieldEnemyPositionSource.cs`, `Bootstrap/SceneComposition/InitialStageCompositionRoot.cs`.

## 전장 공간 입력

| 계약 | 제공 값 | 소비자 |
| --- | --- | --- |
| `IBattlefieldTurretInputSource.CaptureTurretLayout()` | 순수 `BattlefieldSpatialInput` | Core의 터렛 배치 계산 |
| `IBattlefieldTurretInputSource.LayoutChanged` | 실제 배치 변화 알림 | Scene 조립자가 입력 재수집 |
| `IBattlefieldEnemyPositionSource.CaptureEnemyPositions()` | `IReadOnlyList<EnemySpatialInput>` | Match 동적 참가자 갱신 |
| `MatchSession.Battlefield` | topology·frontline·grid 결과 | World/UI/디버그 조회 |

`FieldTurretBattlefieldInputSource`와 `EnemySpawnExecutor`가 각 입력을 제공합니다. `InitialStageCompositionRoot`가 이 값을 조립합니다. 소비자가 Transform을 Domain에 직접 전달하거나 Match의 컬렉션을 직접 수정하지 않습니다.

터렛 배치 변경은 topology 재계산, Player·Enemy 이동은 동적 위치 갱신으로 구분합니다. 현재 grid/영역 진단 기능을 실제 맵 확장·적 경로 정책 전체로 설명하지 마세요.

[World / Spaceship — 공간·씬·진행 상태 목차](../world.md) · [통합 체크리스트](../integration.md)

## Stage 2 물길과 다리 편집

Stage_2 씬의 Core/Grid 아래에서 Field_Map_Base 또는 Field_Map_Water를 선택하고 Stage2 Lake 브러시로 물과 땅을 편집합니다. 다리는 Bridge Horizontal 또는 Bridge Vertical로 상판을 칠하고 Field_Map_Bridge 아래의 상판·난간·그림자를 확인합니다. 지형이나 다리를 바꾼 뒤 일반·대형 NavMesh를 모두 다시 굽고, 상판을 통해 양쪽 육지를 왕복할 수 있는지 확인합니다.

원본 `Docs/02_architecture/09_world/stage2-scene-authoring.md` · 게임 main `0cb146d224fa5efc6ed021bde003ef1cac8397f5`.
