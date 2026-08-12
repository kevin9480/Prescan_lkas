# PreScan 기반 자율주행 시뮬레이션 — LKAS · AEB · 신호 인지 정지 · 자율주차

국민대학교 **4-1 다학제간 캡스톤 디자인** 프로젝트입니다. Siemens Simcenter **Prescan 2022.3.0** + **MATLAB/Simulink**를 이용해, 경로(Path)나 Driver Model 없이 **센서 입력만으로 스스로 주행하는 자율주행 제어 로직**을 구현했습니다.

- 기간: 2025.04 ~ 2025.06
- 소속: 국민대학교 (Kookmin University Smart Embedded System Lab)
- 차량: Audi A3 / 센서: Monochrome Camera, Radar

## 데모

![traffic light stop demo](images/demo_traffic_light_stop.gif)

카메라 뷰에 좌/우 차선까지 거리와 조향(Steer) 값을 실시간으로 오버레이하며, 신호등 앞에서 정지하는 장면입니다.

| 일반 주행 | 커브 대응 |
|---|---|
| ![lane keeping](images/demo_01_lane_keeping.jpg) | ![curve](images/demo_02_curve.jpg) |

| AEB 긴급 정지 (Event 1) | 신호등 인지 정지 (Event 2) |
|---|---|
| ![aeb slowdown](images/demo_aeb_slowdown.jpg) | ![traffic light](images/demo_03_traffic_light_stop.jpg) |

| 주차(Parking) 접근 | 주차 근접 (Steer 100%, 0.1m) |
|---|---|
| ![parking approach](images/demo_04_parking_approach.jpg) | ![parking closeup](images/demo_parking_closeup.jpg) |

## 구현 기능

### 1. LKAS — 차선유지보조 (직접 구현)

<img src="images/model_overview.png" width="600"/>

전체 모델 구성 — 초록 블록이 LKAS 서브시스템입니다.

<img src="images/lkas_hough_transform.png" width="700"/>

Simulink 블록을 이용해 **Hough Transform** 기반으로 차선을 직접 검출하고 조향(steer)값을 산출하도록 구현했습니다. Camera → 이진화(BW) → Hough Transform(Hough/Theta/Rho) → Peak Detection → Embedded MATLAB Function 순으로 라인을 추출해 차선을 유지합니다.

### 2. AEB(긴급제동) & 신호 인지 정지 & 자율주차

<img src="images/aeb_traffic_if_else_logic.png" width="600"/>

신호등 인지·AEB 긴급 정지는 **if-else 블록**으로 액셀(Throttle)·브레이크(Brake) 제어를 분리 구현했고, **액셀과 브레이크가 동시에 동작하는 일이 없도록** 설계했습니다. 이 if-else 블록 내부에 **else-if로 자율주차 기능**까지 함께 구현했습니다.

<img src="images/redlight_if_else_logic.png" width="400"/>

빨간불(Red_Light) 인식 시에는 별도의 if-else 블록으로 브레이크 신호를 보내 정지시킵니다.

## 실행 환경

| 항목 | 내용 |
|---|---|
| 시뮬레이터 | Siemens Simcenter Prescan 2022.3.0 |
| 제어 로직 | MATLAB/Simulink |
| 차량 Dynamics | 2D Simple (Path 미지정, Driver Model None) |
| 제한/초기 속도 | 20km/h |
| OS | Windows (Prescan 요구사항) |

> 원본 Prescan 프로젝트(`.pb`/`.pex`/`.slx`)는 Prescan 라이선스 없이는 실행이 불가능해 이 저장소에는 포함하지 않았습니다. 위 이미지·영상은 실제 시뮬레이션 결과물입니다.

## 담당 역할

LKAS 구현
