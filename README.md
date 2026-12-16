# MiniFab

**웨이퍼 모형 검사·분류 라인**

7인 팀 · C# .NET 8, MQTT, USB Serial

[프로젝트 목록](https://github.com/woozz-517) · [내 담당](#내-담당) · [설계와 검증](#설계와-검증)

## 시연

![웨이퍼 모형 검사 라인의 컨베이어·로봇팔·AGV](docs/images/inspection-line.jpg)

웨이퍼 모형을 자동 공급해 카메라로 검사합니다. 정상 원판은 로봇팔로 팔레트에 적재하고, 불량 원판은 보조 벨트로 이송해 불량 다이를 마킹한 뒤 수거합니다. 사진에는 로봇팔, 컨베이어, AGV 반출 경로가 보입니다.

## 내 담당

- **C# 라인 컨트롤러(R1)**에서 원판별 공정 상태와 여러 장의 연속 공급 조건을 관리했습니다. [원판 상태 추적](line_controller/Domain/ActiveWaferTracker.cs)
- **장치 연동**을 맡아 MQTT 공용 메시지 타입과 명령·상태·응답 예제를 정리했고, 공급 장비의 USB 시리얼 응답 처리를 구현했습니다. [공통 통신 규격](contracts/)
- **장애 복구**에 공급 결과 재조회와 MES 이벤트 미저장분 재전송을 구현했습니다. [공급 복구](line_controller/Application/IntegratedFeedRecovery.cs) · [MES 저장 처리](line_controller/Application/IntegratedMesStorage.cs)

## 설계와 검증

### 연속 공급과 적재 확인

로봇의 `ABOVE` 보고와 CAM3 픽업 위치 비움을 확인해 다음 공급을 판단합니다. 공급용 팔레트 빈칸 후보는 최대 20초 동안 유지하고, 실제 적재 위치는 최신 CAM3 결과로 다시 확인합니다.

### 응답 유실과 재전송

공급 완료 응답이 유실되면 같은 명령 ID로 이미 실행된 결과를 조회해 중복 공급을 방지합니다. MES 저장 확인 전까지 이벤트를 로컬에 보관하고, 재전송 과정에서 중복과 내용 충돌을 구분합니다.

### 공정 흐름과 검증

```text
공급 → 주 벨트 → CAM1 다이 검사 → CAM3 위치·각도 확인 → 로봇 분기
  OK      → A/B 팔레트 적재 → AGV 반출
  NG      → 보조 벨트 → CAM2 위치 확인 → 불량 다이 마킹 → 수거
  UNKNOWN → 보조 벨트 → 수거·기록
```

- **라인 컨트롤러**는 장비 없이 단장·다장 공급 시나리오를 실행할 수 있습니다.
- **MQTT 통합 시험**에서 픽업 위치 비움과 팔레트 상태에 따른 다장 공급 모의 시나리오 8건을 확인했습니다. [시험 코드](tests/line_integration/)
- **WPF 설정 테스트** 4건을 별도로 확인했습니다. [설정 테스트](wpf_hmi/tests/WpfHmi.Tests/FieldSettingsTests.cs)

## 라인 컨트롤러 모의 실행

.NET 8 SDK를 사용할 수 있는 환경에서 저장소 루트의 PowerShell에서 실행합니다.

```powershell
dotnet run --project ./line_controller -- --wafer-demo
dotnet run --project ./line_controller -- --multi-wafer-demo
```

다장 공급 조건은 로컬 MQTT 브로커와 모의 장치를 띄우는 통합 시험으로 확인할 수 있습니다.

```powershell
dotnet build ./line_controller
dotnet run --project ./tests/line_integration -- ./line_controller/bin/Debug/net8.0/LineController.dll --pickup-clearance-only
```

실제 장비 구성에는 브로커 주소, 시리얼 포트, 카메라 보정값, 로봇 티칭값이 필요합니다. 장비별 설정 예시는 소스 폴더에서 확인할 수 있습니다.

소스는 2026년 12월 13일 팀 저장소 커밋 `1eb43ea`를 기준으로 합니다.
