<div align="center">

# VisionCell

### 제품 자동 측정 계측 장비 제어 시스템

<img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=flat-square"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET-8-512BD4?style=flat-square"> <img alt="WPF" src="https://img.shields.io/badge/UI-WPF-0078D4?style=flat-square"> <img alt="Arduino Uno" src="https://img.shields.io/badge/Arduino-Uno-00878F?style=flat-square"> <img alt="ESP8266" src="https://img.shields.io/badge/WiFi-ESP8266-D7473E?style=flat-square">

[**AGV 1호기 실제 주행 · 36초**](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4) · [전체 영상 · 6분 20초](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell.mp4) · [발표 자료](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-with-demo.pptx) · [소스 코드](VisionCell/src/)

</div>

## 프로젝트 개요

기어의 외관과 높이를 검사한 뒤 정상품과 불량품을 서로 다른 팔레트에 쌓습니다. 정상품은 무인운반차(AGV) 1호기가, 불량품은 2호기가 옮깁니다.

정상품을 운반하는 **AGV 1호기의 주행 제어와 WPF 관제 화면**을 맡았습니다. 1호기는 정상품을 실은 팔레트를 하차 지점에 내려놓고 빈 팔레트를 회수해 설비로 돌아옵니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | 제품 자동 측정 계측 장비 제어 시스템 |
| 개발 기간 | 2026.11.12 ~ 2026.12.17 |
| 개발 인원 | 7명 |
| 검사 대상 | 기어의 외관과 높이 |
| 담당 업무 | AGV 1호기 라인 추종, 포크 승강, 운행 명령 전송, 경로 및 이력 표시 |

## 개발 환경 / 기술 스택

| 구분 | 사용 기술 및 장치 |
| --- | --- |
| 개발 언어 | C#, XAML, Arduino C++ |
| 개발 도구 | Visual Studio, Arduino IDE |
| 관제 화면 | Windows, .NET 8, WPF |
| 차량 제어 | Arduino Uno, ESP8266(ESP-01) |
| 통신 | Wi-Fi, HTTP, JSON, UART |
| 위치 감지 | 라인 센서 4개 |
| 구동 장치 | 주행용 DC 모터, 포크 승강용 서보모터 |

## 시연 영상

[![AGV 1호기 실제 주행 · 36초 미리보기](VisionCell/docs/demo/preview.gif)](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell-focus.mp4)

발표 자료 49쪽의 전체 영상 중 02:38~03:14를 발췌했습니다. 실제 차량과 오른쪽 위의 관제 화면을 함께 볼 수 있습니다.

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 공급과 검사 | 기어 공급, 카메라 기반 외관 검사 및 높이 측정 |
| 분류와 적재 | 검사 결과에 따라 정상품과 불량품을 각 팔레트에 적재 |
| 팔레트 운반 | 정상품용 AGV 1호기와 불량품용 AGV 2호기의 이송 작업 |
| 설비 관제 | 공정 상태와 차량 위치, 검사 결과, 운행 이력 조회 |

## 담당 기능

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 주행 제어 | 라인 센서 4개의 조합으로 직진과 좌우 보정을 결정하고 정지선을 감지합니다. | [trackLine](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L267) |
| 팔레트 승강 | 운행 단계별로 후진·회전하고 서보모터로 포크 각도를 바꿉니다. | [advanceMotion](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L227) |
| 일시 정지·재개 | 모터를 멈추고 재개 시 정지해 있던 시간을 보정합니다. | [pauseMission](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L202) |
| Wi-Fi 통신 | 차량 상태를 읽고 출발과 정지 명령을 전송합니다. | [Agv1EspClient.cs](VisionCell/src/소스/VisionCell.Wpf/Agv1EspClient.cs#L46) |
| 상태 동기화 | 주기적으로 수신한 응답을 화면에 반영하고 연결이 끊긴 경우를 처리합니다. | [StationViewModel.Agv1.cs](VisionCell/src/소스/VisionCell.Wpf/StationViewModel.Agv1.cs#L135) |
| 경로와 이력 | 이동 경로, 목적지, 현재 단계, 작업별 시각을 관제 화면에 표시합니다. | [Agv.xaml](VisionCell/src/소스/VisionCell.Wpf/Screens/Agv.xaml#L358) |

## AGV 1호기 제어 구조

```mermaid
flowchart TD
    UI["WPF 관제 화면"] <-->|Wi-Fi| WIFI["ESP8266"]
    WIFI <-->|UART| MCU["Arduino Uno"]
    SENSOR["라인 센서 4개"] --> MCU
    MCU --> MOTOR["주행 모터"]
    MCU --> SERVO["포크 승강용 서보모터"]
```

## 기능별 화면

<details open>
<summary><strong>1. 정상품 운반 AGV 1호기</strong></summary>

발표 자료 49쪽 영상에서 출발부터 복귀까지 순서대로 뽑은 장면입니다.

| 02:41 · 설비에서 출발 | 02:49 · 정상품 팔레트 하차 |
| :---: | :---: |
| ![02:41 · 설비에서 출발](VisionCell/docs/demo/departure.jpg) | ![02:49 · 정상품 팔레트 하차](VisionCell/docs/demo/unload.jpg) |

| 02:56 · 빈 팔레트 쪽으로 방향 전환 | 03:00 · 빈 팔레트 회수 |
| :---: | :---: |
| ![02:56 · 빈 팔레트 쪽으로 방향 전환](VisionCell/docs/demo/next.jpg) | ![03:00 · 빈 팔레트 회수](VisionCell/docs/demo/collect.jpg) |

| 03:08 · 설비로 복귀 | 발표 자료 · 전체 운반 경로 |
| :---: | :---: |
| ![03:08 · 설비로 복귀](VisionCell/docs/demo/return.jpg) | ![발표 자료 · 전체 운반 경로](VisionCell/docs/demo/route.png) |

</details>

<details>
<summary><strong>2. 센서 입력과 주행 제어</strong></summary>

차량의 제어 보드와 센서 구성, 관제 화면에서 확인할 수 있는 운행 정보입니다.

| 제어 보드와 센서 구성 | 운행 위치와 작업 단계 |
| :---: | :---: |
| ![제어 보드와 센서 구성](VisionCell/docs/demo/hardware.png) | ![운행 위치와 작업 단계](VisionCell/docs/demo/monitor.png) |

| 실시간 위치와 차량 정보 | 운행 설정과 이력 조회 |
| :---: | :---: |
| ![실시간 위치와 차량 정보](VisionCell/preview.png) | ![운행 설정과 이력 조회](VisionCell/docs/demo/settings.png) |

</details>

<details>
<summary><strong>3. 운행 설정과 관제 화면</strong></summary>

구간별 후진 시간과 회전 시간, 작업별 포크 각도를 설정합니다.

| 구간별 후진 및 회전 시간 | 작업별 포크 각도 |
| :---: | :---: |
| ![구간별 후진 및 회전 시간](VisionCell/docs/demo/timing.png) | ![작업별 포크 각도](VisionCell/docs/demo/fork.png) |

![출발부터 복귀까지 단계별 시각](VisionCell/docs/demo/history.png)

운행 이력에서는 출발과 하차, 빈 팔레트 회수, 복귀 시각을 순서대로 조회할 수 있습니다.

</details>

## 프로젝트 구조

아래 경로는 [`VisionCell/`](VisionCell/) 폴더를 기준으로 합니다.

| 경로 | 설명 |
| --- | --- |
| [`src/소스/VisionCell.Wpf/VisionCell.sln`](VisionCell/src/소스/VisionCell.Wpf/VisionCell.sln) | 설비 관제 솔루션 |
| [`src/소스/VisionCell.Wpf/Screens/Agv.xaml`](VisionCell/src/소스/VisionCell.Wpf/Screens/Agv.xaml) | 차량 상태와 운행 경로, 작업 이력 화면 |
| [`src/소스/VisionCell.Wpf/Controls/Agv1NavigationPreview.xaml`](VisionCell/src/소스/VisionCell.Wpf/Controls/Agv1NavigationPreview.xaml) | AGV 1호기 이동 경로와 목적지 표시 |
| [`src/소스/VisionCell.Wpf/Agv1EspClient.cs`](VisionCell/src/소스/VisionCell.Wpf/Agv1EspClient.cs) | 차량에 명령을 보내고 상태 응답 검사 |
| [`src/소스/VisionCell.Wpf/StationViewModel.Agv1.cs`](VisionCell/src/소스/VisionCell.Wpf/StationViewModel.Agv1.cs) | 차량 상태 갱신 및 연결 끊김 처리 |
| [`src/소스/VisionCell.Wpf/StationViewModel.Agv1Delivery.cs`](VisionCell/src/소스/VisionCell.Wpf/StationViewModel.Agv1Delivery.cs) | 팔레트 이송 단계와 관제 상태 동기화 |
| [`src/장비/AGV1/agv1_wifi/agv1_wifi.ino`](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino) | 라인 추종, 정지선 감지, 회전 및 포크 제어 |
| [`src/Inspection/`](VisionCell/src/Inspection/) | 검사 카메라 설정과 보정 자료 |
| [`docs/demo/`](VisionCell/docs/demo/) | 기능별 화면과 시연 영상 미리보기 |

## 주요 코드 구성

### 정지선 인식과 다음 동작

[trackLine](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L267)은 센서 네 개가 모두 검은 선을 읽으면 차량을 멈추고 정지선 번호를 한 번 올립니다. 이때 `markerArmed`를 꺼 둡니다. 적어도 한 센서가 검은 선을 벗어나야 다음 정지선을 셀 수 있습니다.

[advanceMotion](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L227)은 정지선 번호에 맞춰 포크 승강, 후진, 회전, 라인 추종을 순서대로 처리합니다.

### 주행선을 놓쳤을 때

[센서 네 개 모두 선을 읽지 못한 시점](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L297)부터 경과 시간을 측정합니다. 선을 다시 찾기 전까지는 아래 기준으로 방향을 바꿉니다.

| 경과 시간 | 차량 동작 |
| --- | --- |
| 0.5초 미만 | 마지막으로 조향한 방향으로 탐색 |
| 0.5초 이상 1.5초 미만 | 반대 방향으로 탐색 |
| 1.5초 이상 3초 미만 | 처음 탐색한 방향으로 복귀 |
| 3초 이상 | 모터 정지 후 `Fault` 상태로 전환 |

### 일시 정지와 재개

[pauseMission](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L202)은 멈춘 시각을 저장합니다. [resumeMission](VisionCell/src/장비/AGV1/agv1_wifi/agv1_wifi.ino#L217)은 정지한 시간만큼 동작 시작 시각을 뒤로 옮깁니다. 주행선을 찾던 중이라면 탐색 시작 시각도 함께 조정합니다. 덕분에 정지한 시간은 3초의 탐색 제한에 포함되지 않습니다.

### 관제 화면과 차량 통신

[Agv1EspClient](VisionCell/src/소스/VisionCell.Wpf/Agv1EspClient.cs#L46)는 `GET /status`로 상태를 읽고 `POST /start`와 `POST /stop`으로 운행을 제어합니다. 응답에서 정지선 번호가 0~4인지, 포크 각도가 0~180도인지 확인합니다. [PollAgv1Async](VisionCell/src/소스/VisionCell.Wpf/StationViewModel.Agv1.cs#L135)는 수신한 상태를 화면에 반영하고 통신에 실패하면 연결 끊김을 표시합니다.
