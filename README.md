# 🏭 VisionCell — 제품 자동 측정 계측 장비 제어 시스템

![C#](https://img.shields.io/badge/C%23-239120?style=flat) ![.NET 8](https://img.shields.io/badge/.NET-8-512BD4?style=flat&logo=dotnet&logoColor=white) ![WPF](https://img.shields.io/badge/UI-WPF-0078D4?style=flat) ![Arduino Uno](https://img.shields.io/badge/Arduino-Uno-00878F?style=flat&logo=arduino&logoColor=white) ![ESP8266](https://img.shields.io/badge/WiFi-ESP8266-D7473E?style=flat&logo=espressif&logoColor=white)

기어의 외관과 높이를 검사한 뒤 판정 결과에 따라 제품을 분류하고 무인운반차로 이송하는 자동화 시스템입니다.

> **정상품 운반 AGV 1호기의 주행 제어와 WPF 관제**를 담당했습니다. 검사와 적재를 마친 정상품을 운반하고 빈 팔레트를 회수하는 구간입니다.

## 📌 프로젝트 개요

적재된 팔레트를 옮긴 뒤 다음 작업에 쓸 빈 팔레트를 다시 공급해야 한 번의 운행이 끝납니다. 1호기는 설비에서 출발해 정상품을 내려놓고 빈 팔레트를 회수한 뒤 설비로 돌아옵니다.

| 개발 기간 | 참여 형태 | 담당 범위 |
| --- | --- | --- |
| 2026.11.12 – 2026.12.17 | 7인 팀 프로젝트 | 정상품 운반 AGV 1호기 |

## 🎥 시연

[**AGV 1호기 실제 주행 · 36초**](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4)　·　[전체 영상 · 6분 20초](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-with-demo.pptx)　·　[소스 코드](src/)

[![AGV 1호기 실제 주행 · 36초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4)

발표 자료 49쪽의 전체 영상 중 02:38~03:14를 발췌했습니다. 실제 차량과 오른쪽 위의 관제 화면을 함께 볼 수 있습니다.

## ⚙️ 주요 기능 — 전체 프로젝트

| 구분 | 기능 |
| --- | --- |
| 공급과 검사 | 기어 공급, 카메라 기반 외관 검사 및 높이 측정 |
| 분류와 적재 | 검사 결과에 따라 정상품과 불량품을 각 팔레트에 적재 |
| 팔레트 운반 | 정상품용 AGV 1호기와 불량품용 AGV 2호기의 이송 작업 |
| 설비 관제 | 공정 상태와 차량 위치, 검사 결과, 운행 이력 조회 |

## 👩‍💻 담당 역할 — 정상품 운반 AGV 1호기

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 주행 제어 | 라인 센서 4개의 조합으로 직진과 좌우 보정을 결정하고 정지선을 감지합니다. | [trackLine](src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L267) |
| 팔레트 승강 | 운행 단계별로 후진·회전하고 서보모터로 포크 각도를 바꿉니다. | [advanceMotion](src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L227) |
| 일시 정지·재개 | 모터를 멈추고 재개 시 정지해 있던 시간을 보정합니다. | [pauseMission](src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L202) |
| Wi-Fi 통신 | 차량 상태를 읽고 출발과 정지 명령을 전송합니다. | [Agv1EspClient.cs](src/소스/VisionCell.Wpf/Agv1EspClient.cs#L46) |
| 상태 동기화 | 주기적으로 수신한 응답을 화면에 반영하고 연결이 끊긴 경우를 처리합니다. | [StationViewModel.Agv1.cs](src/소스/VisionCell.Wpf/StationViewModel.Agv1.cs#L135) |
| 경로와 이력 | 이동 경로, 목적지, 현재 단계, 작업별 시각을 관제 화면에 표시합니다. | [Agv.xaml](src/소스/VisionCell.Wpf/Screens/Agv.xaml#L358) |

## 🔄 AGV 제어 구조

```mermaid
flowchart TD
    UI["WPF 관제 화면"] <-->|Wi-Fi| WIFI["ESP8266"]
    WIFI <-->|UART| MCU["Arduino Uno"]
    SENSOR["라인 센서 4개"] --> MCU
    MCU --> MOTOR["주행 모터"]
    MCU --> SERVO["포크 승강용 서보모터"]
```

## 💡 핵심 구현

### 정지선에서 단계가 두 번 넘어가지 않도록 처리

센서 네 개가 동시에 검은 선을 읽으면 한 지점에 도착한 것으로 판단합니다. `markerArmed`를 해제해 같은 정지선을 여러 번 세지 않고, 선을 벗어난 뒤 다음 감지를 허용합니다.

### 주행선을 놓쳤을 때의 동작

모든 센서에서 선이 사라지면 마지막 조향 방향을 기준으로 선을 다시 찾습니다. `LOST_TIMEOUT_MS`로 지정한 3초 안에 선을 찾지 못하면 모터를 정지하고 `Fault` 상태로 전환합니다.

### 관제 화면과 장비의 연결

[차량 통신](src/소스/VisionCell.Wpf/Agv1EspClient.cs)에서는 `GET /status`로 상태를 조회하고 `POST /start`, `POST /stop`으로 동작을 요청합니다. [경로 표시](src/소스/VisionCell.Wpf/Controls/Agv1NavigationPreview.xaml)와 [이송 상태 동기화](src/소스/VisionCell.Wpf/StationViewModel.Agv1Delivery.cs)는 관제 화면에서 함께 확인할 수 있습니다.

## 🖥️ 기능별 화면

<details open>
<summary><strong>1. 정상품 운반 AGV 1호기</strong></summary>

정상품을 적재한 팔레트를 하차 위치로 옮기고 빈 팔레트를 회수해 설비로 돌아오는 순서를 구현했습니다. 사진은 발표 자료 49쪽 영상에서 1호기가 이동하는 장면을 골랐습니다.

| 02:41 · 설비에서 출발 | 02:49 · 정상품 팔레트 하차 |
| :---: | :---: |
| ![02:41 · 설비에서 출발](docs/demo/departure.jpg) | ![02:49 · 정상품 팔레트 하차](docs/demo/unload.jpg) |

| 02:56 · 빈 팔레트 쪽으로 방향 전환 | 03:00 · 빈 팔레트 회수 |
| :---: | :---: |
| ![02:56 · 빈 팔레트 쪽으로 방향 전환](docs/demo/next.jpg) | ![03:00 · 빈 팔레트 회수](docs/demo/collect.jpg) |

| 03:08 · 설비로 복귀 | 발표 자료 · 전체 운반 경로 |
| :---: | :---: |
| ![03:08 · 설비로 복귀](docs/demo/return.jpg) | ![발표 자료 · 전체 운반 경로](docs/demo/route.png) |

</details>

<details>
<summary><strong>2. 센서 입력과 주행 제어</strong></summary>

라인 센서 4개의 값에 따라 직진하거나 좌우 바퀴의 속도를 조절합니다. 네 센서가 모두 검은 선을 감지하면 정지선으로 처리합니다. 같은 선이 여러 번 집계되지 않도록 선을 벗어난 후 다음 감지를 허용합니다. 주행선을 놓치면 직전 조향 방향을 기준으로 다시 탐색하고 3초 안에 찾지 못하면 모터를 멈추고 오류 상태로 전환합니다.

| 제어 보드와 센서 구성 | 운행 위치와 작업 단계 |
| :---: | :---: |
| ![제어 보드와 센서 구성](docs/demo/hardware.png) | ![운행 위치와 작업 단계](docs/demo/monitor.png) |

| 실시간 위치와 차량 정보 | 운행 설정과 이력 조회 |
| :---: | :---: |
| ![실시간 위치와 차량 정보](preview.png) | ![운행 설정과 이력 조회](docs/demo/settings.png) |

</details>

<details>
<summary><strong>3. 운행 설정과 관제 화면</strong></summary>

WPF에서 출발·일시 정지 명령과 주행 설정을 보냅니다. 일시 정지 후 재개할 때는 멈춰 있던 시간을 보정합니다. 구간별 후진·회전 시간과 작업별 포크 각도를 설정하고 지도에서 현재 위치, 목적지와 작업 단계를 확인할 수 있습니다.

| 구간별 후진 및 회전 시간 | 작업별 포크 각도 |
| :---: | :---: |
| ![구간별 후진 및 회전 시간](docs/demo/timing.png) | ![작업별 포크 각도](docs/demo/fork.png) |

![출발부터 복귀까지 단계별 시각](docs/demo/history.png)

운행 이력에서는 출발과 하차, 빈 팔레트 회수, 복귀 시각을 순서대로 조회할 수 있습니다.

</details>

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 작업자 화면 | C# · .NET 8 · WPF |
| 차량 제어 | Arduino Uno · C++ · 라인 센서 4개 · DC 모터 · 서보모터 |
| 통신 | ESP8266 · Wi-Fi · HTTP · UART |
| 개발 도구 | Visual Studio · Arduino IDE |

## 📁 저장소 구조

```text
VisionCell/
├── src/
│   ├── 소스/VisionCell.Wpf/
│   │   ├── VisionCell.sln
│   │   ├── Agv1EspClient.cs             차량 통신
│   │   ├── StationViewModel.Agv1.cs     연결과 상태 갱신
│   │   ├── Screens/Agv.xaml             관제 화면
│   │   └── Controls/                    경로 표시
│   └── 장비/AGV1/agv1_wifi/             Arduino 주행 제어
├── docs/demo/                  기능별 이미지와 시연 미리보기
└── README.md
```

## 🔧 빌드 환경과 장비 연결

Windows에서 .NET 8 SDK와 Visual Studio의 .NET 데스크톱 개발 도구를 설치하고 [VisionCell.sln](src/소스/VisionCell.Wpf/VisionCell.sln)을 엽니다. NuGet 패키지를 복원한 뒤 WPF 프로젝트를 빌드합니다.

실제 운행에는 제어 보드와 센서, 모터 및 통신 장치가 필요합니다. Arduino 스케치의 `WIFI_SSID`와 `WIFI_PASSWORD`는 예시 값입니다. 장비가 없는 경우 발표 자료의 41~44쪽과 관제 화면을 함께 보면 경로별 동작을 따라갈 수 있습니다.
