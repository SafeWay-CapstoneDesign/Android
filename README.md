<div align="center">

# SafeWay Android

시각장애인용 스마트 지팡이 **SafeWay**와 짝을 이루는 안드로이드 앱입니다.<br />
도보 길안내를 지팡이에 전달하고, 넘어짐을 감지하면 보호자에게 위치를 문자로 보냅니다.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Bluetooth_RFCOMM-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![T map](https://img.shields.io/badge/T_map_API-EF3E42?style=flat-square)

인천대학교 캡스톤디자인 (2024.12 ~ 2025.11)

</div>

<br />

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/home.png" alt="홈" /></td>
    <td align="center" width="33%"><img src="docs/images/device-search.png" alt="지팡이 연결" /></td>
    <td align="center" width="33%"><img src="docs/images/navigation.png" alt="길안내" /></td>
  </tr>
  <tr>
    <td align="center">홈</td>
    <td align="center">지팡이 검색 · 연결</td>
    <td align="center">위치 및 길안내</td>
  </tr>
</table>

## 소개

시각장애인이 흰 지팡이만으로 걸을 때는 발밑의 장애물은 알 수 있지만, 어디서 꺾어야 하는지나 지팡이에 닿지 않는 높이의 장애물은 알기 어렵습니다. 혼자 다니다 넘어져도 가족이 바로 알 방법이 없습니다.

SafeWay는 라즈베리파이를 단 지팡이와 이 앱으로 이 문제를 나눠 맡습니다. 지팡이는 카메라로 앞을 보고 진동으로 장애물을 피하게 하고, 앱은 경로를 계산해 꺾어야 할 지점마다 지팡이에 신호를 보냅니다.

<img src="docs/images/system-overview.png" alt="시스템 구성도" />

## 주요 기능

**지팡이 연결**<br />
주변 블루투스 기기에서 지팡이를 찾아 RFCOMM 소켓으로 연결합니다. 연결은 앱 전체에서 하나의 소켓으로 관리합니다.

**도보 길안내**<br />
T map API로 출발지에서 목적지까지 보행자 경로를 받습니다. 현재 위치에서 가장 가까운 경로 지점을 계속 찾고, 그 지점의 회전 정보(좌회전·우회전·직진·도착)가 바뀔 때마다 지팡이로 보냅니다. 지팡이는 이 신호를 받아 음성으로 안내합니다.

**넘어짐 감지**<br />
백그라운드 서비스가 가속도·자이로 센서를 지켜봅니다. 큰 충격(가속도 25 이상) 직후 움직임이 거의 없으면 넘어진 것으로 보고, 등록된 비상 연락처에 현재 위치가 담긴 지도 링크를 문자로 보냅니다. 같은 사고로 문자가 여러 번 가지 않도록 5초 간격을 둡니다.

**보호자 연동**<br />
보호자 계정을 연결하면 보호자가 사용자의 위치와 알림을 받습니다. 비상 연락처는 여러 명 등록할 수 있습니다.

## 시스템 구성

<img src="docs/images/tech-stack.png" alt="기술 구성" />

| 구성 | 기술 | 저장소 |
|---|---|---|
| 지팡이 | Raspberry Pi, PyTorch(Fast-SCNN), 진동 모터, 스피커 | [Rasbpberry](https://github.com/SafeWay-CapstoneDesign/Rasbpberry) |
| 앱 | Kotlin, T map SDK, Google Play Services Location, OkHttp, Volley | 이 저장소 |
| 서버 | Spring Boot, MariaDB (로그인, 보호자 연결, 위치 공유) | |

## 프로젝트 구조

```
app/src/main/java/com/example/safeway
├── MainActivity.kt              # 하단 탭 (홈, 위치 및 길안내, 알림, 마이페이지)
├── HomeFragment.kt              # 지팡이 연결 전 / 후 홈
├── FindingDeviceFragment.kt     # 블루투스 기기 검색, RFCOMM 연결
├── BluetoothManager.kt          # 연결된 소켓 공유, 메시지 전송
├── LocationShareFragment.kt     # T map 경로, 회전 지점 판정, 지팡이로 전송
├── SearchLocationActivity.kt    # 목적지 검색
├── FallDetectionService.kt      # 넘어짐 감지, 비상 문자 발송
├── EmergencyContactActivity.kt  # 비상 연락처 관리
├── GuardianInterlockActivity.kt # 보호자 연결
└── AlertFragment.kt             # 알림 목록
```

## 시작하기

1. Android Studio에서 프로젝트를 엽니다.
2. `app/libs/`에 T map SDK(`com.skt.Tmap_1.76.jar`)가 있는지 확인합니다.
3. T map, Google Maps API 키를 설정합니다.
4. 블루투스와 위치 권한이 있는 실제 기기에서 실행합니다. 지팡이 연결과 넘어짐 감지는 에뮬레이터에서 확인할 수 없습니다.

## 팀

인천대학교 캡스톤디자인 4인 팀 프로젝트입니다.
