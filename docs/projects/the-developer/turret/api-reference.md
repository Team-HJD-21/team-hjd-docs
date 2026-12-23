---
title: 터렛 API 사용법
---

# 터렛 API 사용법

**기준:** 게임 main `1a03e9a9164e5db94cbc8775162467d08cf63a3b` (2026-11-05), 공개 API·현재 구현 정적 대조.

## 상태 변경 API

| API | 반환 / 사용 규칙 |
| --- | --- |
| `RequestActivation(bool shouldActivate)` | `FieldTurretActivationResult`. 전력 예약·해제까지 내부 처리 |
| `FieldTurretController.RequestActivation(int instanceId, bool shouldActivate)` | 같은 컨트롤러의 등록 터렛에 활성화 요청을 전달; 없는 ID·다른 전력 공급자면 `PowerSourceUnavailable` |
| `IsCoolingDown` / `CoolingDownRemaining` | 과열 회복과 비활성화 뒤 냉각 상태 및 남은 게임 시간 조회 |
| `IsManualOperationBlocked` | 자동 활성화 도중 수동 조작 제한 조회 |
| `CanRepair` | 현재 터렛 상태에서 수리 API를 받을 수 있는지 조회. 입력·거리·호출자 권한 검증은 하지 않음 |
| `CanModifyUpgrades` | 프리팹 레벨 변경의 허용 조건 |
| `SetLocked(bool isLocked)` | bool. 변경 여부; 잠금과 활성 상태를 구분 |
| `ApplyDamage(int damage)` | bool. 실제 체력 변경 여부; 양수가 아닌 피해나 이미 파괴된 대상은 실패 |
| `Restore()` | bool. 파괴 상태 복구 및 최대 체력 회복; 자동 재활성화는 아님 |
| `Repair(int amount)` | bool. 양의 정수 HP를 즉시 더하며 실제 회복이 있을 때만 true |
| `Repair(float healthPerSecond, float deltaTime)` | `FieldTurretRepairResult`. 호출자가 전달한 시간만큼 HP를 누적 회복 |
| `SetDamageBonus(int damageBonus)` | void. 보너스 값을 지정 |
| `AddDamageBonus(int damageBonus)` | void. 보너스 값을 더함 |
| `FieldTurretController.ConfigureUnlockZones(Vector2 cuPosition)` | Inspector의 전용 터렛 Grid 설정으로 셀 거리 구역을 구성하고 첫 구역만 해금 |
| `ConfigureUnlockZones(Vector2 cuPosition, int zoneCount)` | Inspector 설정과 호출 시 지정한 구역 수 사용 |
| `ConfigureUnlockZones(FieldTurretGridConfiguration grid, Vector2 cuPosition, int zoneCount = 4)` | 코드에서 만든 전용 Grid 설정 사용 |
| `UnlockThroughZone(int zone)` | 지정 구역과 더 가까운 구역을 해금; 활성화나 전력 예약은 하지 않음 |
| `TryGetUnlockZone(FieldTurretBase turret, out int zone)` | 컨트롤러가 관리하는 터렛의 현재 셀 거리 구역 조회 |
| `RequestLevelUpgrade(FieldTurretBase nextLevelPrefab, out FieldTurretBase upgradedTurret)` | 같은 허용 조건; 성공 결과 `Upgraded`와 교체된 컴포넌트 반환 |
| `RequestLevelDowngrade(FieldTurretBase previousLevelPrefab, out FieldTurretBase downgradedTurret)` | 같은 허용 조건; 성공 결과 `Downgraded`와 교체된 컴포넌트 반환 |

`RuntimeState`를 직접 바꾸면 컴포넌트의 전력·이벤트 처리와 어긋날 수 있습니다. 외부 변경은 위 API로 요청하세요. 업그레이드 성공 여부도 enum으로 확인하고, 프리팹 교체 성공 뒤에는 반환된 컴포넌트나 ID 재조회 결과를 사용합니다.

해금되고 살아 있는 터렛은 가동·냉각·자동 활성화 중에도 승급·강등할 수 있습니다. 가동 중 새 비용으로 예약을 조정하며 전력이 부족하면 레벨 변경 후 OFF로 전환하고 기존 예약을 회수합니다. 기존 냉각 종료 시각은 새 프리팹으로 넘깁니다.

## Core 지역 Grid와 연결된 경우

`FieldTurretController.Regions`는 Core 지역 상태를 읽는 Port입니다. Core가 Scene에 바인딩되면 기존 `UnlockZones`와 `UnlockedZoneCount`는 황재동의 독립 터렛 테스트용 읽기 모델이며 Core 상태를 대신하지 않습니다. 이때 `ConfigureUnlockZones`는 예외를 내고 `UnlockThroughZone`은 실패를 반환해 이중 쓰기를 막습니다. 구역 해금은 `RegionSceneBinding.TryUnlockThroughZone`, 모드·Grid 변경은 사용자 확인 뒤 `ResetPolicy`로 요청하세요. 상세한 지역·Encounter 상태는 [Core 지역 API](../core/regions-encounters.md)를 확인하세요.

구역은 Core의 `BattlefieldGridConfiguration`과 별개인 `FieldTurretGridConfiguration`을 사용합니다. `FieldTurretController` Inspector 기본값은 맵 275×275, 셀 16×16, 구역 4개입니다. `ConfigureUnlockZones(cuPosition)`은 이 설정을 사용하며, Core Grid 크기를 바꿔도 자동으로 동기화되지 않으므로 맵 설정을 맞춰야 합니다. 구역은 CU 셀에서 상하좌우 셀 거리로 계산하고 새 터렛에도 적용됩니다. Grid 밖 터렛은 잠기며 아직 열리지 않은 구역은 `SetLocked(false)`로 해제할 수 없습니다. 상세 조건은 [실행 흐름의 잠금·해금](runtime-flows.md#62-잠금과-해금)을 확인하세요.

## 활성화 결과

| 결과 | 의미 |
| --- | --- |
| `Activated` / `Deactivated` | 요청대로 상태가 변경됨 |
| `Unchanged` | 요청한 활성 상태와 이미 같음 |
| `Destroyed` / `Locked` | 켜려는 터렛이 파괴·잠금 상태 |
| `CoolingDown` | 꺼진 터렛의 냉각이 끝나기 전에 켜기 요청 |
| `InsufficientPower` | 전력 예약에 실패 |
| `PowerSourceUnavailable` | 전력 공급자가 없거나 초기화되지 않음 |
| `InvalidPowerCost` | 전력 비용이 유효하지 않음 |
| `AutoActivationInProgress` | 자동 재배분 진행 중 개별 활성화 요청이 거부됨 |

켜짐(`IsActivated`)과 공격 가능(`IsOperational`)은 다릅니다. 과열 냉각 중에는 활성·전력 예약을 유지해도 공격하지 않습니다. `IsOperational`은 과열·잠금·파괴 상태까지 반영합니다. 냉각 남은 시간은 `CoolingDownRemaining`을 다시 읽어 표시하세요.

## 피해와 복구 예제

Enemy가 CU와 무기 터렛에 공통으로 피해를 줄 때는 `IDamageableTarget`의 `CurrentHealth`, `MaxHealth`, `IsDestroyed`, `ApplyDamage(int)`를 사용합니다. `FieldTurretBase`와 `ControlUnitHealth`가 구현하며 CU는 Registry·활성화·전력 명령에는 포함되지 않습니다.

`FieldTurretController.TryStartAutoActivation()`은 버튼 시점의 사거리 내 적 수로 후보 순서를 고정하고 활성 터렛을 끈 뒤 전력을 재배분합니다. 전력 반환 중에는 재시도하며 수락부터 게임 시간 60초 쿨타임입니다. 상세 조건은 [실행 흐름](runtime-flows.md)의 자동 활성화를 확인하세요.

```csharp
using TeamHJD.Game.FieldTurrets;

public static bool HitTurret(int id, int damage)
{
    return FieldTurretInstanceRegistry.TryGet(id, out var turret)
        && turret.ApplyDamage(damage);
}
```

위 메서드는 호출 측 클래스 안에 넣습니다. 체력이 0이 되면 터렛은 비활성화·파괴 처리됩니다. `Restore()` 성공 뒤에도 켜려면 별도로 `RequestActivation(true)`을 요청하고 전력 결과를 확인합니다.

## 수리 API

### 즉시 부분 수리

`FieldTurretBase.Repair(int amount)`는 양수 회복량을 즉시 더합니다. 초기화 전·비활성 컴포넌트·잠금·파괴·체력 0·자동 활성화 진행 중에는 false입니다. 만피이거나 실제 회복이 없을 때도 false를 반환합니다.

살아 있는 터렛은 활성·냉각 중에도 최대 체력 이내로 부분 회복할 수 있습니다. 활성 상태·전력 예약·냉각을 유지하고 실제 변경 시 기존 체력·Snapshot 변경 알림을 보냅니다. RuntimeState 직접 수정이나 파괴 복구용 Restore로 대체하지 않습니다.

PlayerSpannerRepair는 같은 씬의 도달 가능한 손상 일반 터렛 하나에 이 API를 요청합니다. CU·Player 임시 터렛은 제외하며 로컬 API로서 서버 권한·수리 RPC·전력/재화 소비를 추가한 계약은 아닙니다. [Player 스패너 연동](../player/combat.md#스패너-공격과-일반-터렛-수리)

### 호출 시간 기준 지속 수리

무기·도구가 사용 가능하고 입력이 유지되며 대상이 사거리 안에 있는지 호출 측에서 확인한 뒤, 유효한 갱신마다 한 번 호출합니다.

```csharp
using TeamHJD.Game.FieldTurrets;
using TeamHJD.Game.FieldTurrets.Contracts;

if (FieldTurretInstanceRegistry.TryGet(id, out var turret))
{
    FieldTurretRepairResult result = turret.Repair(
        healthPerSecond: 10f,
        deltaTime: Time.deltaTime);
}
```

- `healthPerSecond`는 초당 회복 HP입니다. `10f`는 예시값이며 플레이어 설정값을 전달할 수 있습니다.
- `deltaTime`은 이번 호출이 담당하는 게임 시간입니다. `Update`에서는 `Time.deltaTime`, `FixedUpdate`에서는 `Time.fixedDeltaTime`을 사용하고 같은 시간을 중복 전달하지 않습니다.
- 호출을 멈추면 추가 회복도 멈춥니다. 1 HP보다 작은 회복량은 내부에 누적되고 정수 HP가 증가할 때 `Repaired`, 아직 정수 HP가 늘지 않았으면 `Accumulating`을 반환합니다.
- 활성화·OFF 냉각 중 모두 수리할 수 있으며 활성 상태·전력 예약·냉각은 유지됩니다. 최대 체력 도달, 파괴·복구, 재초기화, 레벨 교체 때 미만 누적량이 정리됩니다.
- `CanRepair`는 현재 HP와 터렛 상태만 알려줍니다. 회복 속도·입력·무기·거리·네트워크 권한은 검사하지 않으며, 수리 메서드도 서버 권한이나 중복 호출을 검증하지 않는 로컬 API입니다.
- 속도나 경과 시간이 양수가 아니거나 유한하지 않으면 각각 `InvalidRepairRate`, `InvalidDeltaTime`입니다. 나머지 거부 결과는 `NotInitialized`, `Inactive`, `Locked`, `Destroyed`, `AutoActivationInProgress`이며 만피는 `FullHealth`입니다.
- 즉시 정수 수리와 지속 수리는 같은 체력 처리 경로를 사용합니다. 한 동작에서 두 오버로드를 중복 호출하지 마세요. 지속 수리는 CU 체력에 제공되지 않습니다.

| `FieldTurretRepairResult` | 의미 |
| --- | --- |
| `Repaired` | 이번 호출로 정수 HP가 증가함 |
| `Accumulating` | 유효한 회복량이 누적됐으나 아직 1 HP 미만 |
| `FullHealth` | 이미 최대 체력 |
| `NotInitialized` / `Inactive` | 초기화 전 또는 GameObject/컴포넌트 비활성 |
| `Locked` / `Destroyed` | 잠금 또는 파괴 상태. 파괴 터렛은 `Restore()`로 복구 |
| `AutoActivationInProgress` | 자동 활성화 중 수동 조작 제한 |
| `InvalidRepairRate` / `InvalidDeltaTime` | 양수가 아니거나 NaN/Infinity인 입력 |

## 전력 공급 계약

`IFieldTurretPowerSource`는 `CurrentPower`, `MaximumPower`, `PowerChanged`와 아래 메서드를 제공합니다.

- `TryConsumePower(int power)` → bool
- `TryChangeReservation(int previousPower, int newPower)` → bool
- `ReleasePower(int power)` → void

이는 공급자 구현을 위한 계약입니다. 일반 버튼·AI는 `RequestActivation`을 사용하고 전력을 별도로 소비하지 않습니다. 콘텐츠 업그레이드에 따른 예약 비용 변경 역시 터렛의 업그레이드 API에 맡깁니다.

다음: [스냅샷과 상태 동기화](snapshots.md) · [검증과 제한 사항](testing.md)

## Core Match의 논리 ID 연결 — main 9cf0e16b

FieldTurretBase.TryGetEntityId(out EntityId)는 제작/등록 메타데이터를 읽고 FieldTurretController.OwnsTurret(turret)는 실제 전력 소유자를 확인합니다. InstanceId를 그대로 네트워크 요청에 넣지 않습니다. 동적 생성은 Factory가 실제 등록한 뒤 ITurretEntityRegistration으로 권위자가 정한 논리 ID를 연결하며 생성 실패 rollback도 Feature가 맡습니다. 승급/강등의 객체 교체는 기존 FieldTurret API를 사용합니다. [Core 명령·ID·표시 계약](../core/api-reference.md#공용-터렛-명령과-표시--main-9cf0e16b)을 확인하세요.


## 파괴 전력 반환·우선순위 — main 1a03e9a9

| 공개 API / 값 | 계약 |
| --- | --- |
| `FieldTurretController.DestructionPowerReturnPercent` | 0–100% 파괴 반환 비율 조회, 기본 50%. |
| `TrySetDestructionPowerReturnPercent(float percent)` | 유효 범위만 적용하고 잘못된 값은 false로 거부합니다. 이미 파괴된 터렛을 재정산하지 않습니다. |
| `FieldTurretBase.ReservedPower` | 해당 터렛이 소유한 예약 전력. 가용량·반환 대기량과 구분합니다. |
| `AutoActivationCandidate.FirepowerEfficiency` | 버튼 시점의 유효 공격력 / 활성화 전력량. 전력 0은 0이며 DpsPerPower와 다른 동점 비교값입니다. |

ON 상태 파괴는 실제 예약량에 반환 비율을 적용해 정수 내림한 몫만 반환 대기로 넘기고 나머지는 터렛에 예약합니다. 파괴된 터렛의 ON/OFF는 모두 Destroyed이며 OFF로 잔여 예약을 회수하지 못합니다. Restore 성공 또는 실제 객체 제거 시 잔여분을 정리합니다. 일반 OFF는 즉시 비활성화·반환을 시작하고 남은 과열을 동시에 냉각합니다. 반환 대기는 기존 0.1초당 전력 1 회복 경로이며 즉시 전량 충전이 아닙니다.

#617 자동 활성화는 버튼 시점의 적 수(또는 명시 ScoreProvider) 내림차순 → FirepowerEfficiency 내림차순 → InstanceId 오름차순으로 고정합니다. 현재 ON 터렛을 끈 뒤 다음 후보의 냉각/회복을 기다려 순서를 보존합니다. 현재 가용량 + 반환 예정량으로도 비용을 충족할 수 없는 후보와 잠금·파괴·비활성·등록 해제 후보만 건너뜁니다. 새 후보 추가/재정렬은 하지 않습니다. 수동 조작 제한과 60초 쿨타임은 유지합니다.

**출처:** `Docs/architecture/turrets/api-reference.md`, 현재 `FieldTurretController` 및 `FieldTurretBase`. 성장 트리 초안·회의 타기팅 요구는 공개 구현 API로 가져오지 않았습니다.



원본 `Docs/02_architecture/07_turrets/api-reference.md` · 게임 main 기준 `eef7c748cbbe06295c42fc31b9e0b6718fe9defc`.

## 캠페인 연구 API

우주선에서는 Host의 `FieldTurretResearchSession.TryPurchase(nodeId)`에 카탈로그의 대소문자를 구분하는 고정 ID를 넘깁니다. 구매 가능 상태와 저장 확정에 성공한 경우 세션 상태가 바뀝니다. 게스트에게는 Host 스냅샷을 읽기 전용으로 제공하며, 스냅샷은 해금된 최고 Stage, 토큰 잔액과 노드별 단계를 담습니다.

출격 연동에서는 Host가 월드 복원 전에 같은 씬의 터렛 컨트롤러와 CU를 `TryApplyToField`에 넘깁니다. `FieldTurretController.TryApplyResearch`는 연구가 적용된 전력으로 활성 예약을 다시 계산하며 용량이 부족하면 전체 적용을 거부합니다. `BaseMaximumPower`는 연구 전 기본 용량입니다. Stage_1과 Initial_Stage의 제작 기본값은 500입니다.

원본 `Docs/02_architecture/07_turrets/api-reference.md` · 게임 main `0cb146d224fa5efc6ed021bde003ef1cac8397f5`.
