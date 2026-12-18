# CBNU E9 Digital Twin

충북대학교 학연산공동기술연구원(E9)의 로비와 복도, 피난안내도 및 현장 이미지를 기반으로 NVIDIA Isaac Sim에서 구현한 실내 디지털 트윈 월드입니다. 1·2층 실내 공간과 3층 높이까지 이어지는 양쪽 계단을 구성하여 사족보행 로봇의 실내 주행 및 계단 보행 연구에 활용할 수 있도록 설계했습니다.

![CBNU E9 Two-Floor Structure](worlds/cbnu_haksan_2f_building/preview_two_floor_structure.png)

*위 이미지는 생성 형상을 기반으로 작성한 구조도이며 Isaac Sim 실제 렌더링 화면은 아닙니다.*

## 1. Project Overview

- **목적:** 실제 건물의 실내 구조를 기반으로 복도 주행, 장애물 및 계단 보행 검증용 시뮬레이션 환경 구축
- **개발 언어:** Python, Bash
- **시뮬레이션 환경:** NVIDIA Isaac Sim
- **주요 기술:** OpenUSD(USDA), USD Reference & Sublayer, Physics Collision, Rigid Body, Procedural Geometry
- **개발 기간:** 2026년 9월 (현재 월드 구성 기준)
- **프로젝트 범위:** 1·2층 실내 월드, 3층 높이까지 연결되는 계단, 월드 생성·구조도·정적 검증 도구

**실행 월드:** [cbnu_haksan_2f_building.usda](worlds/cbnu_haksan_2f_building/cbnu_haksan_2f_building.usda)

## 2. Key Features

- **Digital Twin Environment**
  - 피난안내도와 현장 이미지를 기반으로 로비, 복도, 출입문, 기둥 및 엘리베이터 주변 구조 모델링
  - 1층 가구, 전시물, ATM, 안내판 및 택배 상자 구현
  - 2층 내부 가구·전시물·중앙 기둥을 제거하고 가벽과 정면 고정창 배치
  - 석재 바닥, 회색 벽, 금속 난간 및 층별 조명 구성
- **Physics & Locomotion Environment**
  - 바닥, 벽, 슬래브, 계단, 난간 및 가벽에 정적 충돌 형상 적용
  - 1층 택배 상자 16개를 질량·충돌 속성을 가진 동적 강체로 구성
  - 좌우 대칭 계단, 180° 중간참 회전 및 6.4 m 높이까지 연결
  - 계단 아래 공간과 층간 슬래브·천장 개구부를 개방한 형상
  - 미터 단위, Z-up 좌표계 및 층별 로봇 배치 기준점 구성
- **Procedural World Generation**
  - 원본 1층 Stage를 USD Reference로 참조하고 2층 변환 및 객체별 Override 적용
  - 별도 Sublayer로 계단실·개구부·난간·세로 창 관리
  - JSON 기반 문·가구·조명·장애물 배치 생성
  - Python 기반 구조도 생성 및 OpenUSD 형상 검증 자동화
- **World Validation**
  - USD 합성, 층간 접합, 객체 활성 상태, 공통 형상·재질 확인
  - 양쪽 계단의 도착 높이, 중간참, 충돌 형상, 메시 폐합 및 중심 동선 위 2 m 여유 검사
  - 양쪽 세로 창과 조명 위치 및 계단 개구부 간섭 검사

### World Specifications

| 항목 | 모델 값 |
| --- | ---: |
| 1층 / 2층 바닥 높이 | 0 / 3.2 m |
| 층별 실내 높이 | 3.0 m |
| 지붕 상단 높이 | 6.3 m |
| 서측 복도 폭 | 1.73 m |
| 층간 연결부 | 높이 0.2 m, 22개 중 창 위치 2개 대체 |
| 2층 가벽 | 19.2347 × 0.2 × 3.0 m |
| 2층 정면 고정창 모듈 | 4.85 × 2.82 m |
| 패널 조명 | 37개 (1층 16개, 2층 21개) |
| 물리 장면 / 환경광 | PhysicsScene 1개 / DomeLight 1개 |
| 동적 강체 | 1층 택배 상자 16개 |

위 값은 현재 USD 구성의 모델 치수이며 실제 건물의 실측 치수를 보증하지 않습니다. 상세 평면 정보는 [geometry.json](worlds/cbnu_haksan_1f_corridor/config/geometry.json)에서 확인할 수 있습니다.

### Staircase Specifications

| 항목 | 각 계단 모델 값 |
| --- | ---: |
| 계단 개수 | 좌우 대칭 2개 |
| 계단실 내부 폭 × 깊이 | 2.50 × 3.44 m |
| 경사 구간 폭 | 1.10 m |
| 전체 단차 수 | 36개 (경사 구간별 9개) |
| 단높이 | 약 0.1778 m |
| 디딤판 깊이 / 두께 | 0.28 / 0.12 m |
| 중간참 높이 | 1.60 / 4.80 m |
| 중간참 깊이 | 1.20 m |
| 최종 도착참 높이 | 6.40 m |
| 최종 도착참 크기 | 2.50 × 1.20 m |
| 계단실 세로 창 | 1.0 × 5.0 m |

계단은 1층 → 중간참 → 2층 → 중간참 → 3층 높이 도착참까지 연결됩니다. 3층 전체 실내는 구현되어 있지 않습니다.

### Simulation Preview

| 왼쪽 계단 구조 | 오른쪽 계단 구조 |
| --- | --- |
| ![Left Staircase](worlds/cbnu_haksan_2f_building/preview_left_staircase.png) | ![Right Staircase](worlds/cbnu_haksan_2f_building/preview_right_staircase.png) |
| **1층 로비 구조** | **2층 가벽 배치** |
| ![Ground Floor](worlds/cbnu_haksan_1f_corridor/preview_top_view_detailed.png) | ![Upper Floor Partition](worlds/cbnu_haksan_2f_building/preview_upper_partition.png) |

모든 미리보기는 생성 형상을 확인하기 위한 구조도입니다. 실제 Isaac Sim GUI 렌더링 및 로봇 주행 영상은 이 저장소의 검증 자료에 포함되어 있지 않습니다.

## 3. Source Code

| 구분 | 파일 | 내용 |
| --- | --- | --- |
| Main USD World | [`worlds/cbnu_haksan_2f_building/cbnu_haksan_2f_building.usda`](worlds/cbnu_haksan_2f_building/cbnu_haksan_2f_building.usda) | 2층 합성 월드 및 계단 레이어 참조 |
| Original Stage | [`worlds/cbnu_haksan_1f_corridor/cbnu_haksan_1f_corridor.usda`](worlds/cbnu_haksan_1f_corridor/cbnu_haksan_1f_corridor.usda) | 기존 1층 로비·복도 원본 Stage |
| Staircase Layer | [`worlds/cbnu_haksan_2f_building/config/staircases.usda`](worlds/cbnu_haksan_2f_building/config/staircases.usda) | 양쪽 계단, 계단실 창문 및 슬래브 개구부 |
| Geometry Configuration | [`worlds/cbnu_haksan_1f_corridor/config/geometry.json`](worlds/cbnu_haksan_1f_corridor/config/geometry.json) | 1층 치수와 평면 배치 정보 |
| Layout Configuration | [`worlds/cbnu_haksan_1f_corridor/config/`](worlds/cbnu_haksan_1f_corridor/config/) | 문·가구·조명·장애물·건축 요소 설정 |
| World Generation | [`scripts/update_cbnu_haksan_two_floor.py`](scripts/update_cbnu_haksan_two_floor.py) | 1층 참조, 2층 구성 및 계단 레이어 생성 |
| Staircase Generation | [`scripts/build_cbnu_haksan_staircase.py`](scripts/build_cbnu_haksan_staircase.py) | 계단, 중간참, 난간, 창 및 개구부 생성 |
| Architecture Generation | [`scripts/update_cbnu_haksan_architecture.py`](scripts/update_cbnu_haksan_architecture.py) | 건축 요소 배치 생성 |
| Door Generation | [`scripts/update_cbnu_haksan_doors.py`](scripts/update_cbnu_haksan_doors.py) | 문 배치 갱신 |
| Furniture Generation | [`scripts/update_cbnu_haksan_furniture.py`](scripts/update_cbnu_haksan_furniture.py) | 가구 배치 갱신 |
| Lighting Generation | [`scripts/update_cbnu_haksan_ceiling.py`](scripts/update_cbnu_haksan_ceiling.py) | 천장 및 조명 배치 갱신 |
| Dynamic Obstacle Generation | [`scripts/update_cbnu_haksan_dynamic_obstacles.py`](scripts/update_cbnu_haksan_dynamic_obstacles.py) | 동적 택배 상자 배치 갱신 |
| Preview Generation | [`scripts/render_cbnu_haksan_two_floor_preview.py`](scripts/render_cbnu_haksan_two_floor_preview.py) | 2층 건물 구조도 생성 |
| Staircase Preview | [`scripts/render_cbnu_haksan_staircase.py`](scripts/render_cbnu_haksan_staircase.py) | 좌우 계단 구조도 생성 |
| World Validation | [`scripts/test_two_floor_world.py`](scripts/test_two_floor_world.py) | 2층 USD 합성 및 형상·속성 검사 |
| Staircase Validation | [`scripts/test_cbnu_haksan_staircase.py`](scripts/test_cbnu_haksan_staircase.py) | 양쪽 계단 및 머리 위 여유 등 검사 |
| Validation Launcher | [`scripts/test_world_with_isaac_usd.sh`](scripts/test_world_with_isaac_usd.sh) | Isaac Sim OpenUSD 기반 테스트 실행 |
| Assets | [`assets/`](assets/) | 공용 USD 형상·재질·텍스처 |
| References | [`worlds/cbnu_haksan_1f_corridor/reference/`](worlds/cbnu_haksan_1f_corridor/reference/) | 평면 모델링 참고 자료 |
| Documentation | [`docs/`](docs/) | 모델링 및 개선 기록 |

### Run & Build

Isaac Sim의 `File > Open`에서 `worlds/cbnu_haksan_2f_building/cbnu_haksan_2f_building.usda`를 엽니다. 원본 1층 Stage에는 2층 및 최신 계단 변경 사항이 적용되지 않습니다.

기존 월드는 재생성 없이 로드할 수 있습니다. 생성 코드 수정 후 저장소 루트에서 다음 명령을 실행하면 계단 레이어와 2층 Stage를 함께 갱신합니다.

```bash
python3 -B scripts/update_cbnu_haksan_two_floor.py
```

구조도 재생성:

```bash
MPLCONFIGDIR=/tmp/cbnu_matplotlib python3 -B scripts/render_cbnu_haksan_two_floor_preview.py
MPLCONFIGDIR=/tmp/cbnu_matplotlib python3 -B scripts/render_cbnu_haksan_staircase.py
```

2층 Stage 및 양쪽 계단 검증:

```bash
# Isaac Sim 설치 위치에 맞게 변경
export CBNU_ISAAC_ROOT=/home/a/isaacsim
bash scripts/test_world_with_isaac_usd.sh scripts/test_two_floor_world.py
```

1층의 배치 JSON을 수정했다면 대응하는 생성기(문·가구·조명·건축·동적 장애물)를 먼저 실행한 후 2층 월드를 다시 생성합니다. 1층 원본의 별도 검사에는 다음 명령을 사용합니다.

```bash
python3 -B scripts/validate_cbnu_haksan_detail.py
bash scripts/test_world_with_isaac_usd.sh scripts/test_world.py
```

## 4. Development Notes

### Validation

2026년 9월 18일의 기존 변경 기록과 테스트 코드에 명시된 검증 결과입니다.

| 검증 항목 | 기존 결과 | 근거 |
| --- | --- | --- |
| 2층 USD 합성, 층 높이 및 슬래브 연결 | PASS | [2층 월드 검사](scripts/test_two_floor_world.py) |
| 공통 형상·재질 107개 비교, 1층 보존 및 2층 객체 제거 | PASS | [2층 월드 검사](scripts/test_two_floor_world.py) |
| 가벽 접합, 정면 창 및 엘리베이터 문 | PASS | [2층 월드 검사](scripts/test_two_floor_world.py) |
| 패널 조명 37개 및 계단 입구 조명 | PASS | [계단 연장 및 조명 기록](docs/31.57_cbnu_haksan_stair_extension_windows.md) |
| 양쪽 계단, 6.4 m 도착 높이 및 개구부 | PASS | [계단 검사](scripts/test_cbnu_haksan_staircase.py) |
| 정적 충돌, 메시 폐합, 중앙 동선 및 2 m 여유 | PASS | [계단 검사](scripts/test_cbnu_haksan_staircase.py) |
| 세로 창, 유리 재질 및 물리 속성 | PASS | [계단 연장 및 창문 기록](docs/31.57_cbnu_haksan_stair_extension_windows.md) |

검증은 OpenUSD 형상·속성에 대한 검사입니다. 실제 GUI 반영, 로봇의 계단 주행 성능 및 물리 시뮬레이션 성공 여부를 의미하지 않습니다.

### Environment & Limitations

- 피난안내도와 현장 이미지를 참고한 근사 월드로, 실측 CAD 모델 또는 측량 수준의 복원은 아닙니다.
- 현재 월드는 2층 실내 및 3층 높이의 도착참까지 제공하며 3층 실내 전체는 미구현 상태입니다.
- 엘리베이터 및 출입문 개폐 애니메이션, 로봇 모델·제어 정책 연동은 이 저장소의 구현 범위에 포함되지 않습니다.
- 상대경로 USD 참조를 사용하므로 저장소 이동 시 `assets/`와 `worlds/`를 함께 유지해야 합니다.
- 월드 생성은 Python 표준 라이브러리, 구조도 생성은 NumPy·Matplotlib, USD 검증은 Isaac Sim에 포함된 OpenUSD 환경을 사용합니다. 검증 래퍼의 인자를 생략하면 1층 검사로 실행됩니다.
- 생성된 Stage와 계단 레이어는 재생성 시 덮어쓰므로 변경은 생성 코드에 반영해야 합니다. `geometry.json`만 수정하면 원본 벽·바닥이 자동 재생성되지 않으므로 원본 Stage와 생성 코드·검증 기준도 확인해야 합니다.

### References & Documentation

- [피난안내도 참고 이미지](worlds/cbnu_haksan_1f_corridor/reference/evacuation_diagram_annotated.png)
- [1층 로비 상세 구현](docs/30.2_cbnu_haksan_1f_lobby_detail.md)
- [2층 건물 합성](docs/31.43_cbnu_haksan_two_floor_building.md)
- [정면 고정창](docs/31.45_cbnu_haksan_upper_entrance_window.md)
- [2층 문·가구·택배 제거](docs/31.46_cbnu_haksan_upper_floor_clear.md), [디스플레이 제거](docs/31.47_cbnu_haksan_upper_displays_clear.md)
- [엘리베이터 문 복원](docs/31.48_cbnu_haksan_upper_elevators_restore.md), [중앙 기둥 제거](docs/31.49_cbnu_haksan_upper_columns_clear.md)
- [가벽 정렬](docs/31.53_cbnu_haksan_partition_corner.md)
- [복도 조명 보강](docs/31.54_cbnu_haksan_upper_corridor_lighting.md), [조명 회전](docs/31.55_cbnu_haksan_corridor_light_rotation.md)
- [양쪽 계단 구현](docs/31.56_cbnu_haksan_staircases.md)
- [3층 높이 계단 연장 및 세로 창](docs/31.57_cbnu_haksan_stair_extension_windows.md)

관련 주행 연구의 E9·E10 촬영 결과는 별도 [CBNU_E10 저장소](https://github.com/KweonTJ/CBNU_E10)에서 확인할 수 있습니다.
