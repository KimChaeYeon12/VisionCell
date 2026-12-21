# 제품 자동 측정 계측 장비 제어 시스템 | VisionCell

기어의 외관과 높이를 검사하고 판정 결과에 따라 제품을 분류·적재한 뒤 무인운반차(AGV)로 운반하는 자동화 시스템입니다.

- **개발 기간** 2026.11.12 ~ 2026.12.17
- **참여 형태** 7인 팀 프로젝트
- **담당 파트 기술** C# · .NET 8 · WPF · C++ · Arduino Uno · ESP8266

**담당 역할**　정상품 운반 AGV 1호기의 주행과 팔레트 승강을 제어하고 WPF 관제 화면에서 운행 상태를 확인하거나 설정을 조정할 수 있도록 구현했습니다.

[**AGV 1호기 실제 주행 · 36초**](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4)　·　[전체 영상 · 6분 20초](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-with-demo.pptx)　·　[소스 코드](src/)

[![AGV 1호기 실제 주행 · 36초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4)

발표 자료 49쪽의 전체 영상 중 02:38~03:14를 발췌했습니다. 실제 차량과 오른쪽 위의 관제 화면을 함께 볼 수 있습니다.

## 기능별 화면

### 1. 정상품 운반 AGV 1호기

정상품을 적재한 팔레트를 하차 위치로 옮기고 빈 팔레트를 회수해 설비로 돌아오는 순서를 구현했습니다. 아래 사진은 발표 자료 49쪽 시연 영상의 1호기 구간입니다.

| 02:41 · 설비에서 출발 | 02:49 · 정상품 팔레트 하차 |
| :---: | :---: |
| ![02:41 · 설비에서 출발](docs/demo/departure.jpg) | ![02:49 · 정상품 팔레트 하차](docs/demo/unload.jpg) |

| 02:56 · 빈 팔레트 쪽으로 방향 전환 | 03:00 · 빈 팔레트 회수 |
| :---: | :---: |
| ![02:56 · 빈 팔레트 쪽으로 방향 전환](docs/demo/next.jpg) | ![03:00 · 빈 팔레트 회수](docs/demo/collect.jpg) |

| 03:08 · 설비로 복귀 | 발표 자료 · 전체 운반 경로 |
| :---: | :---: |
| ![03:08 · 설비로 복귀](docs/demo/return.jpg) | ![발표 자료 · 전체 운반 경로](docs/demo/route.png) |

### 2. 센서 입력과 주행 제어

라인 센서 4개의 값에 따라 직진하거나 좌우 바퀴의 속도를 조절합니다. 네 센서가 모두 검은 선을 감지하면 정지선으로 처리합니다. 같은 선이 여러 번 집계되지 않도록 선을 벗어난 후 다음 감지를 허용합니다. 주행선을 놓치면 직전 조향 방향을 기준으로 다시 탐색하고 3초 안에 찾지 못하면 모터를 멈추고 오류 상태로 전환합니다.

| 제어 보드와 센서 구성 | 운행 위치와 작업 단계 |
| :---: | :---: |
| ![제어 보드와 센서 구성](docs/demo/hardware.png) | ![운행 위치와 작업 단계](docs/demo/monitor.png) |

| 실시간 위치와 차량 정보 | 운행 설정과 이력 조회 |
| :---: | :---: |
| ![실시간 위치와 차량 정보](preview.png) | ![운행 설정과 이력 조회](docs/demo/settings.png) |

### 3. 운행 설정과 관제 화면

WPF에서 출발·일시 정지 명령과 주행 설정을 보냅니다. 일시 정지 후 재개할 때는 멈춰 있던 시간을 보정합니다. 구간별 후진·회전 시간과 작업별 포크 각도를 설정하고 지도에서 현재 위치, 목적지와 작업 단계를 확인할 수 있습니다.

| 구간별 후진 및 회전 시간 | 작업별 포크 각도 |
| :---: | :---: |
| ![구간별 후진 및 회전 시간](docs/demo/timing.png) | ![작업별 포크 각도](docs/demo/fork.png) |

![출발부터 복귀까지 단계별 시각](docs/demo/history.png)

운행 이력에서는 출발과 하차, 빈 팔레트 회수, 복귀 시각을 순서대로 조회할 수 있습니다.

## 제어 구조

```mermaid
flowchart TD
    UI["WPF 관제 화면"] <-->|Wi-Fi| WIFI["ESP8266"]
    WIFI <-->|UART| MCU["Arduino Uno"]
    SENSOR["라인 센서 4개"] --> MCU
    MCU --> MOTOR["주행 모터"]
    MCU --> SERVO["포크 승강용 서보모터"]
```

## 코드 살펴보기

| 구간 | 관련 파일 | 확인할 내용 |
| --- | --- | --- |
| 운반 순서 | [StationViewModel.Agv1Delivery.cs](src/소스/VisionCell.Wpf/StationViewModel.Agv1Delivery.cs) | 팔레트 이송 작업을 관리하는 흐름입니다. |
| 장비 통신 | [Agv1EspClient.cs](src/소스/VisionCell.Wpf/Agv1EspClient.cs) | 관제 프로그램에서 AGV와 통신하는 부분입니다. |
| 제어 보드 | [agv1_wifi.ino](src/장비/AGV1/agv1_wifi/agv1_wifi.ino) | 센서 입력에 따른 주행과 포크 동작을 처리합니다. |
| 경로 표시 | [Agv1NavigationPreview.xaml](src/소스/VisionCell.Wpf/Controls/Agv1NavigationPreview.xaml) | 차량의 운행 위치를 보여 주는 화면입니다. |

## 빌드와 확인

Windows에서 .NET 8 SDK와 Visual Studio의 .NET 데스크톱 개발 도구를 설치하고 [VisionCell.sln](src/소스/VisionCell.Wpf/VisionCell.sln)을 엽니다. NuGet 패키지를 복원한 뒤 WPF 프로젝트를 빌드합니다.

실제 운행에는 제어 보드와 센서, 모터 및 통신 장치가 필요합니다. Arduino 스케치의 `WIFI_SSID`와 `WIFI_PASSWORD`는 예시 값입니다. 장비가 없는 경우 발표 자료의 41~44쪽과 관제 화면을 함께 보면 경로별 동작을 따라갈 수 있습니다.
