# 🏭 ProductionLine — YOLO 기반 실시간 생산라인 검사·제어 및 AI 기술지원 시스템

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/WinForms-5C2D91?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/YOLO-00FFFF?style=flat&logo=yolo&logoColor=black"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white"/>
</p>

<p align="center">
  C# WinForms + ASP.NET Core + YOLO(ONNX) + Arduino 기반 생산라인 검사 시스템<br/>
  컨베이어 위 휴대폰을 실시간으로 검사·분류하고, 검사 기록 · 문제 조치 · AI 상담 · 채팅을 하나로 통합했습니다.
</p>

---

## 📌 프로젝트 개요

컨베이어 벨트로 이동하는 휴대폰을 카메라로 촬영하고, YOLO 모델(ONNX)로 기종과 표면 깨짐을 검출해 **정상 · 불량 · 판정 불가**로 판정하는 생산라인 검사 시스템입니다.

작업자 앱은 영상 분석을 별도 스레드에서 수행해 분석 중에도 화면이 멈추지 않도록 하고, 불량 판정 시 Arduino로 명령을 보내 서보 모터가 불량품을 자동 분류합니다. 검사 결과와 인식 사진은 서버를 통해 SQLite DB와 파일로 저장되고, 관리자 앱에서 다중 라인 현황·이력·통계를 확인합니다.

라인에 문제가 생기면 작업자가 문제를 등록하고 조치 내용을 기록하며(발생 → 확인 → 조치 중 → 완료 요청 → 관리자 종결), 문제별 관리자 채팅과 AI 상담(Gemini, 실패 시 매뉴얼 답변)으로 기술지원을 받을 수 있습니다.

---

## ⚙️ 주요 기능

### 작업자 앱 (C# WinForms) — 담당 파트

| 기능 | 설명 |
|------|------|
| **실시간 검사** | 카메라 연결 → 검사 시작 → 프레임 취득 → YOLO 분석 → 결과 표시 → 기록 대상 판단 → 장비 연동·서버 저장 |
| **비동기 분석** | `Task.Run` + `await`로 영상 분석을 별도 작업에서 수행해 UI 스레드 차단 방지 |
| **반복 집계 방지** | 제품 감지 상태를 관리해 같은 제품이 연속 프레임에 잡힐 때 중복 집계 감소 |
| **컨베이어 제어** | COM 포트 선택, 벨트 연결·구동·정지, 시리얼 명령(RUN 등)과 응답 확인 |
| **불량 자동 분류** | 자동 분류 ON + 불량 판정 + 벨트 구동 중일 때 `RecognizeAsync`로 이동시간·유지시간 전달 → 서보 55° 회전 후 복귀 |
| **센서 상태 표시** | DHT11 온습도, MQ-9 가스 값 수신·검증, 미수신·측정 실패를 정상으로 표시하지 않음 |
| **검사 기록** | 검사 결과·사유·신뢰도·기종·사진을 서버에 저장, 검사 이력 조회, 정상률 계산 |
| **문제 및 조치** | 문제 상태 관리, 조치 내용 기록과 완료 요청, 문제별 관리자 채팅 |
| **원격 제어 응답** | 관리자 앱 → 서버 → 작업자 앱 → Arduino 순서의 원격 명령 수행·응답 |
| **AI 상담 연동** | 서버의 AI 상담 기능을 작업자 화면에서 호출, 연결·응답 상태 표시 |

### 관리자 앱 (C# WinForms)

| 기능 | 설명 |
|------|------|
| **다중 라인 대시보드** | 라인별 상태 카드, 대표 라인 상세 |
| **사용자 관리** | 계정 추가·수정, 역할·라인 권한 |
| **이력 · 통계** | 검사 이력, 인식 사진 조회, 통계 |
| **문제 종결** | 작업자 완료 요청 종결 또는 반려 |
| **원격 제어** | 벨트 · 가속 · 긴급정지 · 서보 상태 표시와 원격 조작, 전체 정지 |

### 서버 (ASP.NET Core) · AI · 영상처리

| 기능 | 설명 |
|------|------|
| **REST API** | HTTP/JSON, 인증·권한, 서버 자동 찾기(UDP 5051) |
| **데이터 저장** | SQLite(계정·검사·문제·이력·채팅), 검사 사진 파일 저장 |
| **AI 상담** | Gemini 기반 상담, 미설정·실패 시 기본 매뉴얼 답변 |
| **단체 채팅** | 활성 계정 전원이 참여하는 채팅 |
| **YOLO 학습** | 아이폰·다른 휴대폰·표면 깨짐 사진 라벨링, 학습, ONNX 변환 |

---

## 🔄 시스템 구조

```
[카메라] ─▶ [작업자 앱 (YOLO/ONNX 분석)] ◀──HTTP/JSON (TCP 5050)──▶ [ASP.NET Core 서버] ◀──▶ [SQLite DB · 사진 파일]
                    │                                                    ▲         │
               USB Serial                                                │         └──▶ [Gemini AI 상담]
                    ▼                                                    │
     [Arduino Mega] ─▶ 컨베이어 · 서보 · DHT11 · MQ-9         [관리자 앱] ─┘
```

### 데이터 흐름

> **검사** : 카메라 → 작업자 앱(YOLO 분석) → 결과 표시 → HTTP → 서버 → DB · 사진 저장

> **불량 분류** : 작업자 앱(불량 판정) → USB Serial → Arduino → 이동시간 뒤 서보 55° → 유지시간 뒤 0° 복귀

> **원격 제어** : 관리자 앱 → 서버 → 작업자 앱 → Arduino → 응답은 반대 경로

> **AI 상담** : 작업자 앱 → 서버 → AI 상담 서비스(Gemini) → 답변 반환

---

## 🎬 시연 영상

[![시연 영상](https://img.youtube.com/vi/S6Tsq25iF4w/0.jpg)](https://youtu.be/S6Tsq25iF4w)

> 클릭하면 영상으로 이동합니다.

---

## 📁 프로젝트 구조

```
ProductionLine/
├── 00_Shared/            # 공용 DTO · API 클라이언트 · 채팅/연결 UI
├── 01_AdminApp/          # 관리자 앱
├── 02_UserApp/           # ★ 작업자 앱 (담당)
│   └── ProductionLine.UserApp/
│       ├── Program.cs                    # 시작 · 연결 · 로그인
│       ├── UserMainForm.cs               # 메뉴 · 화면 갱신 · 검사 이력 · 문제 조치
│       ├── CameraInspection.cs           # 비동기 분석 · 검사 저장
│       ├── CameraSession.cs              # 카메라 영상 취득
│       ├── HardwareControls.cs           # 인식 결과와 분류 연결
│       ├── ConveyorControls.cs           # 구동 · 정지 버튼
│       ├── ConveyorSerialController.cs   # RunAsync · RecognizeAsync 시리얼 명령/응답
│       ├── HardwareSerialProtocol.cs     # 센서 응답 해석 · 값 검증
│       ├── RemoteWorker.cs               # 관리자 원격 명령 수행 · 응답
│       ├── IssueChat.cs                  # 문제별 관리자 채팅
│       └── AiConsultationApi.cs          # AI 상담 호출
├── 03_Server/            # ASP.NET Core 서버 · SQLite
├── 04_Vision/            # YOLO 검출 (ONNX 모델 · 샘플)
├── 05_AiAssistant/       # AI 상담 (Gemini · 매뉴얼)
├── 06_TrainingTool/      # 라벨링 · 학습 · ONNX 변환
├── hardware/             # Arduino 펌웨어 (ConveyorYoloControl)
├── docs/ · scripts/      # 문서 · 빌드/실행 스크립트
└── ProductionLineSystem.sln
```

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **작업자 · 관리자 앱** | C#, WinForms, .NET 8, async/await |
| **서버** | ASP.NET Core (.NET 8), REST API, UDP 서버 탐색 |
| **데이터베이스** | SQLite, Entity Framework Core |
| **영상처리** | YOLO, Microsoft.ML.OnnxRuntime, OpenCvSharp4 |
| **AI** | Google Gemini API (매뉴얼 기반 대체 응답) |
| **하드웨어** | Arduino Mega, 스텝 모터(PUL/DIR) 컨베이어, 서보 모터, DHT11, MQ-9 |
| **통신** | HTTP/JSON (TCP 5050), UDP 5051, USB Serial |
| **IDE** | Visual Studio 2022, Arduino IDE |

---

## ▶️ 실행 방법

```powershell
.\scripts\build.ps1
.\scripts\run-server.ps1
.\scripts\run-admin.ps1
.\scripts\run-user.ps1
```

- 서버는 한 PC에서만 실행합니다. 작업자 앱은 같은 네트워크의 서버를 자동으로 찾습니다(UDP 5051).
- Gemini 키는 서버 PC의 환경 변수 `GEMINI_API_KEY`로 설정하며 저장소에 포함하지 않습니다.
- 초기 계정과 상세 실행 방법은 `인수인계_final_last.md`를 참고합니다.

---

## 👥 팀 구성 (5팀)

| 이름 | 역할 | 담당 |
|------|------|------|
| **장서진** | **팀원 [확인필요]** | **작업자 앱 화면, 실시간 검사 실행 흐름, 결과 표시·저장 요청, 검사 이력 조회, Arduino·컨베이어 제어 연동, 불량 자동 분류, 문제·조치 UI, 서버·영상처리·AI 상담 기능 연동** |
| 문성찬 | **[확인필요]** | 영상처리, YOLO 모델 학습 |
| 김하균 | **[확인필요]** | ASP.NET Core 서버, DB, 공용 API |
| 공도현 | **[확인필요]** | AI 상담, 단체 채팅 |
| 조영준 | **[확인필요]** | 관리자 앱 |
