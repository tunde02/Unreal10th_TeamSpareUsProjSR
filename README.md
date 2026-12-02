<div align="center">

<!-- TODO: 스팀 헤더 캡슐 이미지(920x430) 또는 대표 트레일러 GIF를 추가하세요 -->
<!-- <img src="docs/images/steam_header_capsule.png" alt="SpareUs Header" width="100%" /> -->

# 🚀 SPARE US `ProjectSR`

<img src="./img/SpareUsTitle.png" width="50%">

### *"에어락이 열리는 순간, 중력도 안전도 사라진다. 12일 동안 살아남아라."*

[![Engine](https://img.shields.io/badge/Unreal%20Engine-5.8-1b2838?style=for-the-badge&logo=unrealengine&logoColor=66c0f4)](https://www.unrealengine.com/)
[![Language](https://img.shields.io/badge/C%2B%2B-98.5%25-1b2838?style=for-the-badge&logo=cplusplus&logoColor=66c0f4)]()
[![Platform](https://img.shields.io/badge/Windows-DX12%20SM6-1b2838?style=for-the-badge&logo=windows&logoColor=66c0f4)]()
[![License](https://img.shields.io/badge/License-MIT-1b2838?style=for-the-badge&logoColor=66c0f4)](LICENSE)

`우주 생존` `무중력 유영` `자원 회수` `크래프팅` `함선 관리` `운석 회피` `싱글플레이어`

</div>

---

| | 상점 요약 정보 (STORE INFO) |
| :--- | :--- |
| **타이틀** | **SpareUs** (`ProjectSR`) |
| **개발사** | 디벨로켓 언리얼엔진 10기 3팀 **살려다오 (Team SpareUs)** |
| **장르** | 우주 생존 · 자원 회수(Salvage) · 크래프팅 · 함선 업그레이드 |
| **개발 기간** | 2026년 8월 25일 ~ 2026년 9월 14일 |
| **플레이 모드** | 싱글플레이어 · 일차별 자동 체크포인트 세이브 지원 |
| **지원 기능** | ✅ 키보드/마우스 (Enhanced Input) · ✅ 자동 저장 (`USurvivalSaveSubsystem`) · ✅ 3D 중력/무중력 전환 · ✅ Lumen & Ray Tracing |

---

## 📖 게임에 대해 (ABOUT THIS GAME)

끝없는 심우주에 표류한 단 한 척의 우주선.  
선체는 낡았고, 에너지는 바닥을 드러내며, 3일마다 거센 **태양풍**이 몰아칩니다.  
설상가상으로 어둠 속에서는 우주선을 노리는 **운석**들이 끊임없이 접근해 옵니다.

당신이 할 수 있는 일은 단 하나.  
에어락을 열고 무중력 우주 공간으로 나가 표류하는 잔해를 수거하고, 부품을 제작해 우주선과 레이저를 강화하며 **12일간의 극한 생존**을 완수하는 것입니다.

> *"선실 밖으로 나가는 순간 산소가 줄어듭니다. 운석이 다가올 때 선실 밖에 있다면, 그 자리에서 끝입니다."*

---

## ✨ 주요 특징 (KEY FEATURES)

### 🌌 1. 중력과 무중력을 오가는 우주 유영 & 자원 회수
<!-- ![Zero-G Salvage](docs/images/feature_zerog.gif) -->
- 에어락 버튼(`ADoorButtonActor`)을 눌러 우주선 밖으로 나서는 순간, **일반 중력 보행**에서 **3D 무중력 유영(`CMOVE_ZeroGravity`)**으로 물리·조작·애니메이션이 매끄럽게 전환됩니다.
- 시선 방향으로 우주 공간에 떠다니는 잔해(`AItemActor`)를 포착해 회수하세요.
- 무중력 공간에서는 산소가 계속 소모되며, 산소가 바닥나면 체력이 급격히 감소합니다. 휴대용 산소통을 챙겨 탐사 시간을 확보하세요.

### ☄️ 2. 운석 충돌 경보 — 조향 회피 & 레이저 요격
<!-- ![Meteor Defense](docs/images/feature_meteor.gif) -->
- 하루의 끝이 다가오면 우주선 레이더가 운석 접근을 감지하고 **경보 스크린과 예상 경로 UI**를 띄웁니다.
- 메인 패널에서 **우주선을 조향해 운석 궤도를 회피**하거나, **우주선 에너지를 소모해 레이저(`ULazerComponent`)로 운석을 요격·파괴**하세요.
- 운석이 파괴되거나 충돌할 때 **Geometry Collection 파쇄 연출**, 전용 효과음, **충격 카메라 셰이크(`UMeteorImpactCameraShake`)**가 현장감을 극대화합니다.

### ☀️ 3. 12일 생존 루프와 3일 주기의 태양풍
<!-- ![Survival Loop](docs/images/feature_loop.gif) -->
- 매일 **[탐사 및 정비 → 운석 이벤트 → 일일 정산 → 자동 저장]**의 긴장감 넘치는 사이클이 반복됩니다.
- 하루가 끝날 때마다 우주선 운영 에너지(`OperationalEnergy`)가 정산됩니다. 에너지가 충분하면 체력(50%)과 산소(100%)가 회복되지만, 에너지가 부족하면 산소 회복이 **70%**로 제한됩니다.
- **3일마다 태양풍(Solar Wind)**이 우주선을 강타합니다. 초기 피해 `10`에서 시작해 회차마다 `+5`씩 강해지므로, 내구도 수리와 함선 강화가 필수입니다.
- **최종 목표**: **12일차** 정산과 마지막 태양풍을 버텨내면 생존 성공(`Cleared`)!

### 🔧 4. 자원 제작 & 우주선·레이저 업그레이드
<!-- ![Crafting and Upgrade](docs/images/feature_upgrade.gif) -->
- 우주선 내부 **메인 패널(`AMainPanelActor`)**에서 상태 점검, 창고 관리, 아이템 제작, 함선 업그레이드를 모두 수행할 수 있습니다.
- **원자적 재료 시스템**: 플레이어 인벤토리와 우주선 창고의 재료를 통합 계산하여 제작·업그레이드를 진행합니다.
- **단계별 해금 구조**: 우주선 레벨을 올리면 최대 내구도·에너지가 즉시 회복되고, 잠겨 있던 **상위 제작 레시피**가 해금됩니다. 레이저 레벨은 우주선 레벨 미만까지 강화할 수 있습니다.

### 💾 5. 일차별 자동 체크포인트
- 하루의 운석 이벤트와 정산을 무사히 마치면 일차, 플레이어 체력/산소, 우주선·레이저 스탯 및 내구도/에너지, 인벤토리와 창고 상태가 **자동 저장**됩니다.
- 메인 메뉴에서 언제든 **이어하기**로 다음 날부터 도전을 재개할 수 있습니다.

---

## 🎒 생존 보급품 및 아이템 도감 (13종)

| 카테고리 | 아이템 | 역할 |
| :--- | :--- | :--- |
| **🔩 수집 자원** | 고철(`Scrap`), 플라스틱(`Plastic`), 전선(`ElectricWire`), 고장난 배터리(`BrokenBattery`), 설계도(`Blueprint`), 업그레이드 칩(`UpgradeChip`) | 아이템 제작 및 우주선·레이저 업그레이드 핵심 재료 |
| **🫁 산소 보급** | 휴대용 산소통(`PortableOxygenTank`), 대용량 휴대용 산소통(`HighCapacityPortableOxygenTank`) | 우주 유영 중 플레이어 산소 즉시 회복 |
| **⚡ 에너지 보급** | 배터리(`Battery`), 대용량 배터리(`HighCapacityBattery`) | 우주선 에너지 충전 (일일 운영 & 레이저 발사용) |
| **🛡️ 선체 수리** | 철판(`Plate`), 고급 철판(`HighQualityPlate`), 철판 묶음(`PlateBundle`) | 운석·태양풍으로 손상된 우주선 내구도 수리 |
| **👨‍🚀 장비** | 우주복(`SpaceSuit`), 채집 도구(`DragMachine`), 무기(`Weapon`) 슬롯 지원 | 장착 시 최대 스탯 및 이동 성능 보정 |

---

## 🕹️ 조작 가이드 (CONTROLS)

| 입력 액션 | 중력 상태 (우주선 내부) | 무중력 상태 (우주 공간) |
| :--- | :--- | :--- |
| **이동 (`IA_Move`)** | 전 / 후 / 좌 / 우 보행 | 카메라 시선 기준 3D 추진 이동 |
| **시점 (`IA_Look`)** | 카메라 회전 | 카메라 회전 |
| **점프 / 상승 (`IA_Jump`)** | 점프 | 수직 상승 |
| **웅크리기 / 하강 (`IA_Crouch`)** | 웅크리기 | 수직 하강 (홀드) |
| **부스트 (`IA_Boost`)** | 달리기 | 무중력 고속 추진 |
| **상호작용 (`IA_Interact`)** | 에어락 버튼 · 메인 패널 · 아이템 조작 | 표류 아이템 회수 |
| **인벤토리 (`IA_Inventory`)** | 인벤토리 열기 / 닫기 (드래그 앤 드롭 지원) | 인벤토리 열기 / 닫기 |
| **일시정지 메뉴** | 플레이 메뉴 토글 | 플레이 메뉴 토글 |

---

## 💻 시스템 요구 사항 (SYSTEM REQUIREMENTS)

| 항목 | 최소 사양 (MINIMUM) | 개발 및 권장 환경 (RECOMMENDED) |
| :--- | :--- | :--- |
| **운영체제** | Windows 10 64-bit | Windows 10 / 11 64-bit |
| **그래픽 API** | DirectX 12 (Shader Model 6) | DirectX 12 (SM6) · Hardware Ray Tracing 지원 GPU |
| **렌더링 기능** | Lumen GI/Reflections, Virtual Shadow Maps | Lumen, Ray Tracing, Substrate 활성화 |
| **빌드 환경** | Unreal Engine 5.8 | Unreal Engine 5.8 + Visual Studio 2022 (C++ 게임 개발) |

---

## 🛠️ 개발자 노트 & 기술 사양 (DEVELOPER NOTES)

> 아래 섹션은 **코드 리뷰어 및 개발자**를 위한 프로젝트 아키텍처, 최적화 기법, 자동화 테스트, 빌드 방법의 전체 명세입니다.

<details open>
<summary><b>🏛️ 1. 핵심 C++ 시스템 아키텍처</b></summary>

<br/>

- **생존 게임 루프 (`ASurvivalLoopActor`, `AMainMenuGameMode`)**
  - 상태 머신: `Ready → Playing → WaitingForMeteor → (다음 일차 / Cleared / GameOver)`
  - 일차별 맵 스케줄(`FSurvivalMapEntry`, `DT_PT_001` ~ `DT_PT_007`)에 따라 스폰 테이블·운석 난이도 동적 전환
  - 종료 사유(`ESurvivalEndReason`): `ShipDestroyed`, `PlayerDied`, `MeteorCollision`, `SolarWind`
- **플레이어 & 커스텀 무브먼트 (`APlayerCharacter`, `UInSpaceMovementComponent`, `UPlayerAnimInstance`)**
  - `UCharacterMovementComponent`를 상속한 커스텀 모드 `CMOVE_ZeroGravity` (`PhysCustom` / `PhysZeroGravity`) 구현
  - `UPlayerAnimInstance`가 `GroundSpeed`, `LocalVelocity`, `Speed3D`, `bIsZeroGravity`, `bIsBoosting`, `bIsCrouching`을 AnimGraph에 전달하여 중력/무중력/웅크리기 BlendSpace 전환
  - `UStatComponent` (`FStatChangeCommand` 최근 50건 이력 추적), `UEquipComponent`, `UInteractionComponent` (`IInteractInterface`)
- **우주선 & 업그레이드 (`ASpaceShipActor`, `USpaceShipUpgradeComponent`, `ULazerComponent`, `UMeteorAvoidanceComponent`)**
  - `IDurabilityInterface`, `IInventoryComponentInterface` 구현으로 결합도 최소화
  - `FSpaceShipUpgrade`, `FLazerUpgrade` DataTable 기반 업그레이드 및 `FShipUpgradePreview` 제공
  - 다중 인벤토리 원자적 재료 차감(`UInventoryComponent::ProcessIngredients`), 우주선-레이저 레벨 종속성 검증, 업그레이드 시 레시피 자동 해금 및 `RestoreRecipeUnlocks` 복원 지원 *(레거시 `UMachineArmComponent`는 직렬화 호환용으로 보존, 런타임 비활성화)*
- **커맨드 패턴 인벤토리 & 전략 패턴 아이템 액션 (`UInventoryComponent`, `UCraftingComponent`, `UItemAction`)**
  - `FInventoryCommand`: `Add`, `Subtract`, `Search`, `Move`, `Drop`, `Use`, `Clear`, `ModifySize`, `Equip` 9종 커맨드 단일 진입점(`ExecuteCommand`) + 드래그 앤 드롭 임시 슬롯(`UTemporarySlotWidget`)
  - `UItemAction` (`EditInlineNew`, `DefaultToInstanced`): `UBatteryItemAction`, `UOxygenTankItemAction`, `UPlateItemAction`, `UEquipItemAction`
  - `UCraftingComponent`: `FRecipeTableRow` (`DT_RecipeDataTable`) 기반 해금 여부·재료·빈 슬롯 사전 검증
- **UI / UX (`ASRMainHUD`, `UMainUserWidget`, `UMainPanelUserWidget`, `UShipUpgradeDetailUserWidget`)**
  - 메인 메뉴(`WBP_MainMenu` + 게임 가이드 6종 + 볼륨/키 설정), 인게임 HUD(체력/산소/내구도/에너지/일차/경보/운석 경로/결과 화면), 메인 패널(상태/창고/제작/업그레이드)
  - 3D 월드 상호작용 대상 포커스 시 카메라를 향하는 `UWidgetComponent` 안내 UI 표시

</details>

<details open>
<summary><b>🧬 2. 클래스 상속 구조 (Class Hierarchy)</b></summary>

<br/>

```text
AActor
├── ASurvivalLoopActor                      생존 게임 루프 (일차 진행, 정산, 태양풍, 클리어/게임오버)
├── ASpaceShipActor                         우주선 본체 [IDurability, IInventoryComponent]
├── ASpaceShipVisualActor                   우주선 외형·메시 계층 액터
├── AMainPanelActor                         우주선 메인 콘솔 패널 [IInteract]
├── ADoorButtonActor                        에어락 개폐 버튼 [IInteract]
├── ASpaceRootActor                         우주 공간 상대 회전 기준 루트 액터
├── AItemActor                              월드 표류 아이템 [IPoolable, IInteract]
│   └── AMeteorItemActor                    운석 액터 (파괴·충돌 처리)
└── ACharacter
    └── APlayerCharacter                    플레이어 캐릭터 [IStat, IInventory, IEquip]

AGameModeBase / AHUD
├── AMainMenuGameMode                       메인 메뉴 전용 게임 모드 (이어하기/새 게임 분기)
├── AProjectSRGameMode                      인게임 기본 게임 모드
└── ASRMainHUD                              인게임 메인 HUD (우주선/캐릭터/생존루프 바인딩)

UActorComponent
├── UCharacterMovementComponent
│   └── UInSpaceMovementComponent           중력/무중력(CMOVE_ZeroGravity) 커스텀 무브먼트
├── UStatComponent                          플레이어 체력·산소 관리 및 FStatChangeCommand 이력
├── UEquipComponent                         장비 슬롯(SpaceSuit / DragMachine / Weapon) 장착 관리
├── UInventoryComponent                     커맨드 패턴 인벤토리 & 다중 인벤토리 원자적 재료 처리
├── UCraftingComponent                      DataTable 기반 레시피 해금 및 제작 검증/실행
├── UInteractionComponent                   시선 라인트레이스 기반 상호작용 대상 포커스/실행
├── ULazerComponent                         운석 요격 레이저 (에너지 비례 데미지·파괴)
├── UMeteorAvoidanceComponent               운석 탐지, 경보 타이머, 회피 경로 계산
├── USpaceShipUpgradeComponent              우주선·레이저 단계별 업그레이드 및 레시피 해금
└── UMachineArmComponent                    머신암 컴포넌트 (레거시 직렬화 호환용, 런타임 은퇴)

USubsystem
├── UWorldSubsystem
│   ├── UObjectPoolSubsystem                O(1) 액터 오브젝트 풀링 (DoNotSpawn / Grow / ReuseOldest)
│   ├── UItemActorFactorySubsystem          오브젝트 풀 + FStreamableManager 비동기 아이템 스폰
│   └── UTickableWorldSubsystem
│       └── USpaceSalvageWorldSubsystem     표류 아이템·운석 스폰/디스폰 및 우주 공간 동기화
└── UGameInstanceSubsystem
    └── USurvivalSaveSubsystem              일차 완료 체크포인트 저장/복원 (USurvivalSaveGame)

UPrimaryDataAsset
├── UItemDataAsset                          아이템 메타데이터 & Soft Reference 비동기 로딩
│   └── UEquipmentDataAsset                 장비 전용 데이터 에셋 (스탯 보정치 포함)
├── UItemCraftDataAsset                     제작 데이터 에셋
├── UObjectPoolDataAsset                    오브젝트 풀 구성 에셋 (초기/최대 크기, 정책)
├── USpaceMapDataAsset                      일차별 우주 구역 데이터 (아이템/운석 스폰 규칙)
├── USpaceShipDataAsset                     우주선 기본 스탯 데이터
├── ULazerDataAsset                         레이저 기본 스탯 데이터
└── UMachineArmDataAsset                    머신암 데이터 (레거시 호환)

UObject (Item Action — Strategy Pattern)
└── UItemAction                             아이템 사용 액션 추상 베이스 (EditInlineNew)
    ├── UBatteryItemAction                  우주선 에너지 충전
    ├── UOxygenTankItemAction               플레이어 산소 회복
    ├── UPlateItemAction                    우주선 내구도 수리
    └── UEquipItemAction                    장비 슬롯 장착

UAnimInstance / UCameraShakeBase / UDeveloperSettings
├── UPlayerAnimInstance                     중력/무중력/웅크리기 BlendSpace 연동 AnimInstance
├── UImpactCameraShakePattern               충격 진동 패턴 (UCameraShakePattern)
├── UMeteorImpactCameraShake                운석 충돌 카메라 셰이크
├── USolarWindCameraShake                   태양풍 피해 카메라 셰이크
└── UObjectPoolSettings                     오브젝트 풀 에셋 프로젝트 설정 (DefaultGame.ini)

UUserWidget
├── (인게임 HUD)
│   ├── UMainUserWidget                     인게임 최상위 HUD [IWidgetStackHost]
│   ├── UPlayerStatUserWidget               플레이어 스탯 컨테이너 (HP / 산소)
│   ├── UPlayerHPBarUserWidget              플레이어 체력 바
│   ├── USpaceSuitOxygenUserWidget          우주복 산소 게이지
│   ├── USpaceShipStatUserWidget            우주선 스탯 컨테이너 (내구도 / 에너지)
│   ├── USpaceShipDurabilityUserWidget      우주선 내구도 바
│   ├── USpaceShipEnergyUserWidget          우주선 에너지 바
│   ├── UInventoryAlarmUserWidget           인벤토리 용량 경보
│   ├── USpaceShipAlarmUserWidget           우주선 상태 경보
│   ├── UDayCountUserWidget                 현재 일차 표시
│   ├── UMeteorWarningUserWidget            운석 접근 경고 화면
│   ├── UMeteorEventUserWidget              운석 이벤트 HUD
│   └── UMeteorRouteUserWidget              운석 예상 이동 경로 UI
├── (메인 패널 & 업그레이드)
│   ├── UMainPanelUserWidget                메인 패널 최상위 위젯 [IOpenableWidget, IWidgetStackHost]
│   ├── UMainPanelHomeUserWidget            메인 패널 홈 화면
│   ├── USpaceShipStatusUserWidget          우주선 종합 상태 (Actor / Lazer / MachineArm Status)
│   ├── USpaceShipUpgaradeMainUserWidget    업그레이드 메인 화면 [IWidgetStackHost]
│   ├── USpaceShipUpgradeSelectUserWidget   업그레이드 대상 선택
│   └── UShipUpgradeDetailUserWidget        업그레이드 상세 공통 베이스 (재료·버튼·검증)
│       ├── USpaceShipUpgradeUserWidget     우주선 업그레이드 상세
│       ├── ULazerUpgradeUserWidget         레이저 업그레이드 상세
│       └── UMachineArmUpgradeUserWidget    머신암 업그레이드 (레거시)
├── (인벤토리 & 제작)
│   ├── UInventoryWindowWidget              인벤토리/창고 창 [IOpenableWidget]
│   ├── UItemManagerWidget                  아이템 슬롯 관리자
│   ├── UInventorySlotWidget                개별 인벤토리 슬롯 (드래그 앤 드롭)
│   ├── UTemporarySlotWidget                드래그 중 임시 슬롯
│   ├── UManufactureWidget                  아이템 제작 화면
│   ├── URecipeListWidget                   해금 레시피 목록
│   ├── URecipeListElementWidget            개별 레시피 항목
│   ├── UManufactureIngredientItemWidget    필요 재료 행
│   ├── UManufactureResultItemWidget        제작 결과물 미리보기
│   └── UResultItemWidget                   제작 결과 아이콘
└── (메뉴 & 결과)
    ├── UPlayMenuUserWidget                 일시정지 메뉴 [IOpenableWidget]
    └── UGameResultUserWidget               게임 클리어 / 게임 오버 결과 화면
```

</details>

<details>
<summary><b>⚡ 3. 성능 최적화 및 서브시스템 설계</b></summary>

<br/>

1. **O(1) 오브젝트 풀링 (`UObjectPoolSubsystem` + `UObjectPoolSettings`)**
   - `TDoubleLinkedList` + `TMap`으로 활성 액터 순서를 O(1)로 관리하며 `DoNotSpawn`, `Grow`, `ReuseOldest` 3가지 풀 정책 지원
   - `DefaultGame.ini` (`[/Script/ProjectSR.ObjectPoolSettings]`)에서 `DA_ItemActorPool`, `DA_MeteorItemActorPool` 자동 등록
2. **비동기 에셋 로딩 (`UItemActorFactorySubsystem` + `FStreamableManager`)**
   - `UItemDataAsset` (`UPrimaryDataAsset`, `AssetManagerSettings` 등록)의 `ItemActorClass`, `Icon`, `Mesh`를 `TSoftClassPtr`/`TSoftObjectPtr`로 분리해 스폰 및 UI 표시 시점에 비동기 로드
3. **우주 월드 관리 (`USpaceSalvageWorldSubsystem`, `ASpaceRootActor`)**
   - `UTickableWorldSubsystem`으로 표류 아이템 스폰/디스폰, 운석 타이머, 우주선 회전 시 우주 공간 상대 회전 동기화 및 일차 종료 시 비동기 작업 취소/풀 반환(`ClearDayActors`)
4. **전용 콜리전 채널 분리 (`DefaultEngine.ini`)**
   - `Projectile` (`ECC_GameTraceChannel1`), `MeteorActor` (`ECC_GameTraceChannel2`), `SpaceShipActor` (`ECC_GameTraceChannel3`) 채널을 분리해 운석-우주선 간 오버랩만 선택적으로 처리

</details>

<details>
<summary><b>🧪 4. 자동화 테스트 (Unreal Automation Tests)</b></summary>

<br/>

에디터 `Tools → Session Frontend → Automation`에서 `ProjectSR`로 검색해 실행할 수 있습니다.

| 테스트 이름 | 파일 | 검증 내용 |
| :--- | :--- | :--- |
| `ProjectSR.Survival.ProgressionAndDeath` | `SurvivalLoopTests.cpp` | 일차 진행, 맵 스케줄, 중력/무중력 전환, 3일 주기 태양풍 누적 피해, 실내/실외 운석 충돌 판정 |
| `ProjectSR.Survival.DailyResources` | `SurvivalLoopTests.cpp` | 일일 에너지 정산, 에어락 안전 구역, 산소 고갈 피해 |
| `ProjectSR.Upgrade.AtomicIngredients` | `ShipUpgradeTests.cpp` | 다중 인벤토리 원자적 재료 소모, 중복 인벤토리/드래그 슬롯 차단, 실패 시 롤백 |
| `ProjectSR.Upgrade.Progression` | `ShipUpgradeTests.cpp` | 우주선-레이저 레벨 제한, 레시피 미연결 차단, 업그레이드 반영 및 레시피 해금 |

</details>

<details>
<summary><b>📁 5. 프로젝트 폴더 구조 & 실행 방법</b></summary>

<br/>

```text
Unreal10th_TeamSpareUsProjSR/
├── ProjectSR/
│   ├── Config/                         # DefaultEngine.ini, DefaultGame.ini, DefaultInput.ini
│   ├── Content/
│   │   ├── Blueprint/                  # 팀원별 블루프린트, WBP, DataAsset, DataTable, 레벨
│   │   │   ├── GeunSuYoon/TestGame/Lv04_TestFinal.umap   # 최종 게임플레이 맵
│   │   │   ├── tunde02/Data/           # 아이템 DataAsset(13종), 레시피 DataTable, 풀 에셋
│   │   │   ├── ehwayng/Blueprint/      # 캐릭터 AnimBP, BlendSpace, Enhanced Input
│   │   │   └── fractalnumber/          # 메인 메뉴·HUD·제작 WBP, SFX, Fracture 메시
│   │   ├── FirstPerson/                # 메인 메뉴 부트 맵 (Lvl_FirstPerson.umap)
│   │   ├── Maps/                       # 우주 배경 맵 (LV_SpaceWorld.umap)
│   │   └── SFX/ & ExtraAsset/ & Space_Creator_Pro/
│   ├── Source/ProjectSR/
│   │   ├── ProjectSR.Build.cs          # EnhancedInput, UMG, Slate, Niagara, StateTree 등
│   │   └── Public/ & Private/
│   │       ├── Animation/ · Camera/ · Command/ · CommonHeader/
│   │       ├── Component/ · Config/ · Data/ · Framework/ · Interface/
│   │       ├── Item/ · MainPanel/ · Player/ · RootActor/ · Save/
│   │       └── SpaceShip/ · Widget/
│   └── ProjectSR.uproject              # Unreal Engine 5.8
├── LICENSE
└── README.md
```

**실행 절차**
1. `git clone https://github.com/GeunSuYoon/Unreal10th_TeamSpareUsProjSR.git`
2. `ProjectSR/ProjectSR.uproject` 우클릭 → **Generate Visual Studio project files**
3. Visual Studio에서 `Development Editor` / `Win64` 빌드 후 `.uproject` 실행
4. 메인 메뉴(`/Game/FirstPerson/Lvl_FirstPerson`) 또는 최종 플레이 맵(`/Game/Blueprint/GeunSuYoon/TestGame/Lv04_TestFinal`)에서 플레이

> 업그레이드 DataTable 및 WBP 바인딩 상세 가이드는 [`UpgradeSetup.md`](ProjectSR/Source/ProjectSR/Private/SpaceShip/UpgradeSetup.md) 참고

</details>

---

## 👥 개발진 (CREDITS — Team SpareUs)

| 개발자 | 담당 분야 |
| :--- | :--- |
| **[@GeunSuYoon](https://github.com/GeunSuYoon)** | 우주선 코어(`SpaceShipActor`, `Lazer`, `MeteorAvoidance`, `Upgrade`, `MainPanel`), 생존 루프(`SurvivalLoopActor`), 월드 서브시스템(`SpaceSalvageWorldSubsystem`), 세이브/로드(`SurvivalSaveSubsystem`), HUD/메인 패널 통합, 자동화 테스트 |
| **[@tunde02](https://github.com/tunde02)** | 아이템 데이터(`ItemDataAsset`, 13종) 및 사용 액션(`ItemAction` 4종), 커맨드 패턴 인벤토리(`InventoryComponent`) & 드래그 앤 드롭 UI, 제작 시스템(`CraftingComponent`), 오브젝트 풀링(`ObjectPoolSubsystem`), 비동기 아이템 팩토리(`ItemActorFactorySubsystem`) |
| **[@fractalnumber](https://github.com/fractalnumber)** | 메인 메뉴·HUD·인벤토리·제작 UI/UX(WBP & 아이콘), 우주선 메시 계층화, 우주 배경/맵 세팅, 운석 디스트럭터블 메시(Geometry Collection) 및 운석/레이저 SFX·이펙트 |
| **[@ehwayng](https://github.com/ehwayng)** | 플레이어 캐릭터(`PlayerCharacter`), 중력/무중력 커스텀 무브먼트(`InSpaceMovementComponent`), 캐릭터 애니메이션(`PlayerAnimInstance`, 중력/무중력/웅크리기 BlendSpace), 스탯(`StatComponent`, `StatCommand`) & 장비(`EquipComponent`) |

---

<div align="center">

**MIT License** · Copyright © 2026 **Team SpareUs (디벨로켓 언리얼엔진 10기 3팀 살려다오)**

</div>
