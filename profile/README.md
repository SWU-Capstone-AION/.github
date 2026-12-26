<img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/cover.png" alt="AION 아이온 대표 이미지" width="100%">

# AION 아이온

> **아이들 곁의 따뜻한 시선**
> 통합학급 선생님의 관찰 공백을 채우는 ASD 아동 상동행동 AI 실시간 감지 · 알림 서비스

AION은 **AI Always-ON**, 항상 켜져 있는 AI라는 뜻입니다.
태블릿 카메라로 자폐스펙트럼장애(ASD) 아동의 상동행동을 감지하고, 심박수를 보조 지표로 활용해 위험 단계를 판단한 뒤 선생님께 알립니다.

## 왜 만들었나요?

**상동행동**은 머리나 팔을 흔드는 것처럼 같은 행동을 반복하는 ASD의 특성입니다. 무조건 멈춰야 하는 행동은 아니지만, 심한 문제 행동에 앞서 나타나기도 해서 미리 알아차리는 것이 중요합니다.

- 자폐성 장애 학생은 2021년 15,215명에서 2025년 25,614명으로 **약 1.7배** 늘었습니다.
- 특수교사 1명이 맡는 학생은 평균 **4.27명**으로, 법정 기준인 4명보다 많습니다.

선생님 혼자 모든 순간을 지켜보기는 어렵습니다. AION은 놓치기 쉬운 신호를 대신 알아차리고, 알리고, 기록합니다.

<sub>출처: 국립특수교육원, 2025 특수교육 주요 현황</sub>

## 주요 기능

<img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/main-function.png" alt="상동행동 감지, 실시간 알림, 감지 기록 리포트" width="100%">

| 기능 | 설명 |
|---|---|
| **상동행동 감지** | 규칙 기반 판별기와 딥러닝 분류기의 점수를 합쳐 실시간으로 감지합니다. |
| **실시간 알림** | 위험 상황이 되면 선생님 휴대폰으로 바로 알림을 보냅니다. |
| **감지 기록 리포트** | 쌓인 기록을 일간 · 주간 · 월간 그래프와 분석 문구로 보여줍니다. |

<img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/flow.png" alt="감지, 알림, 리포트로 이어지는 흐름" width="100%">

### 아동을 위한 안정 콘텐츠

<img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/calm-contents.png" alt="심호흡 가이드, AR 미니게임, 도움 요청 버튼, 보상 시스템" width="100%">

- **심호흡 가이드**: 화면 속 구의 움직임을 보며 천천히 숨을 쉽니다.
- **AR 미니게임**: 잡초 뽑기와 칠판 지우기로 반복 행동을 목적 있는 활동으로 바꿔 봅니다.
- **도움 요청 버튼**: 말로 표현하기 어려울 때 버튼을 눌러 선생님을 부릅니다.
- **보상 시스템**: 훈련을 마치면 구슬을 모을 수 있습니다.

## 시스템 구조

<img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/architecture.png" alt="아동 앱, 서버, Firebase, 교사 앱으로 이루어진 시스템 구조도" width="100%">

행동 판단은 태블릿 안에서 끝납니다. 서버에는 카메라 영상을 보내지 않고, 감지 결과 · 심박수 · 도움 요청만 보냅니다.

## 기술 스택

**Android**

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin">
<img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
<img src="https://img.shields.io/badge/CameraX-3DDC84?style=flat-square&logo=android&logoColor=white" alt="CameraX">
<img src="https://img.shields.io/badge/Retrofit-48B983?style=flat-square&logo=square&logoColor=white" alt="Retrofit">

**AI**

<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white" alt="MediaPipe">
<img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite">

**Watch**

<img src="https://img.shields.io/badge/Wear%20OS-4285F4?style=flat-square&logo=wearos&logoColor=white" alt="Wear OS">
<img src="https://img.shields.io/badge/Health%20Services-EA4335?style=flat-square" alt="Health Services">

**Server**

<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
<img src="https://img.shields.io/badge/Django%20REST%20Framework-A30000?style=flat-square&logo=django&logoColor=white" alt="Django REST Framework">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Neon-00A98F?style=flat-square&logo=neon&logoColor=white" alt="Neon">
<img src="https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white" alt="Render">

**Firebase**

<img src="https://img.shields.io/badge/Authentication-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Authentication">
<img src="https://img.shields.io/badge/Firestore-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firestore">
<img src="https://img.shields.io/badge/Cloud%20Messaging-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Cloud Messaging">

## 팀원

<table>
  <tr>
    <td align="center" valign="top" width="20%">
      <img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/team/minji.png" alt="장민지" width="110"><br>
      <b>장민지</b> (팀장)<br>
      <sub>PM<br>UX/UI Designer<br>Back-End Developer</sub><br>
      <a href="https://github.com/wkdalswlwkd"><sub>@wkdalswlwkd</sub></a>
    </td>
    <td align="center" valign="top" width="20%">
      <img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/team/eunseo.png" alt="고은서" width="110"><br>
      <b>고은서</b><br>
      <sub>PM<br>Android Developer</sub><br>
      <a href="https://github.com/goeunseogo"><sub>@goeunseogo</sub></a>
    </td>
    <td align="center" valign="top" width="20%">
      <img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/team/jeongah.png" alt="문정아" width="110"><br>
      <b>문정아</b><br>
      <sub>UX/UI Designer<br>AI/ML Developer</sub><br>
      <a href="https://github.com/Jeonga322"><sub>@Jeonga322</sub></a>
    </td>
    <td align="center" valign="top" width="20%">
      <img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/team/jeeun.png" alt="이제은" width="110"><br>
      <b>이제은</b><br>
      <sub>Android Developer<br>AI/ML Developer</sub><br>
      <a href="https://github.com/jeeun-swu"><sub>@jeeun-swu</sub></a>
    </td>
    <td align="center" valign="top" width="20%">
      <img src="https://raw.githubusercontent.com/SWU-Capstone-AION/.github/main/profile/images/team/jiyeon.png" alt="이지연" width="110"><br>
      <b>이지연</b><br>
      <sub>Android Developer<br>Back-End Developer</sub><br>
      <a href="https://github.com/jiyeoniii"><sub>@jiyeoniii</sub></a>
    </td>
  </tr>
</table>

## 저장소

| 저장소 | 내용 |
|---|---|
| [App](https://github.com/SWU-Capstone-AION/App) | 교사용 · 아동용 안드로이드 앱, 워치 심박 모듈 |
| Server (비공개) | 감지 기록 저장, 알림 발송, 리포트 API |

<br>

<sub>© 2026 AION 아이온</sub>
