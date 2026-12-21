# 제품 자동 측정 계측 장비 제어 시스템 | VisionCell

기어의 외관과 높이를 검사하고 판정 결과에 따라 제품을 분류·적재한 뒤 무인운반차(AGV)로 운반하는 자동화 시스템입니다.

- **개발 기간** 2026.11.12 ~ 2026.12.17
- **참여 형태** 7인 팀 프로젝트
- **담당 파트 기술** C# · .NET 8 · WPF · C++ · Arduino Uno · ESP8266

[소스 코드](src/)　·　[발표 자료 다운로드 ⤓](https://github.com/KimChaeYeon12/VisionCell/releases/download/presentation/VisionCell.pptx)

정상품을 운반하는 AGV 1호기가 작업을 마치면 빈 팔레트를 회수해 설비로 돌아옵니다. 관제 화면에는 차량의 위치와 다음 목적지, 작업 단계와 운행 이력이 표시됩니다.

![AGV 1호기 위치와 작업 상태를 표시하는 WPF 관제 화면](preview.png)

## 담당 장비 — 정상품 운반 AGV 1호기

AGV의 주행과 팔레트 승강을 제어하고 WPF 관제 화면을 구현했습니다.

## 운행 순서

정상품 팔레트 운반 → 지정 위치에 하차 → 빈 팔레트 회수 → 설비 복귀

## 제어 구조

```mermaid
flowchart TD
    UI["WPF 관제 화면"] <-->|Wi-Fi| WIFI["ESP8266"]
    WIFI <-->|UART| MCU["Arduino Uno"]
    SENSOR["라인 센서 4개"] --> MCU
    MCU --> MOTOR["주행 모터"]
    MCU --> SERVO["포크 승강용 서보모터"]
```

- **주행 제어** — 라인 센서 4개로 주행선과 정지선을 감지하고 모터를 제어해 방향을 바꾸거나 정지하도록 했습니다.
- **팔레트 이송** — 작업 단계에 따라 서보모터로 포크 각도를 조절해 팔레트를 올리고 내립니다.
- **주행 설정** — WPF 화면에서 구간별 후진·회전 시간과 작업별 포크 각도를 조정할 수 있도록 했습니다.
- **관제 화면** — 경로 지도에 현재 위치를 표시했습니다. 작업자는 목적지와 작업 단계, 포크 각도를 확인하고 출발과 일시 정지를 제어할 수 있습니다.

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
