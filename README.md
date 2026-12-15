# MiniFab

[프로젝트 목록](https://github.com/woozz-517)

인쇄 패턴이 붙은 웨이퍼 모형을 자동 공급하고, 영상으로 다이별 결함을 검사해 정상 원판은 로봇으로 적재하고 불량 원판은 마킹한 뒤 수거하는 소형 반도체 라인입니다. 7인 팀 프로젝트에서 **R1 라인 컨트롤러와 공통 통신 규격**을 담당했습니다.

## 담당한 구현

- **장비 제어와 원판 추적.** C# 라인 컨트롤러에서 원판별 공급·검사·분기·적재 상태와 장비 동작 조건을 관리했습니다. 명령 ID로 MQTT와 USB 시리얼 응답을 대조해 지연·중복 응답을 구분했습니다.
- **여러 원판의 연속 공급.** 로봇의 `ABOVE` 보고와 CAM3 픽업 위치 비움을 확인한 뒤 다음 공급을 판단합니다. 공급을 위해 최대 20초간 기억한 빈칸 후보와 실제 적재에 사용하는 최신 CAM3 결과를 각각 관리합니다.
- **장애 복구와 기록.** 공급 완료 응답이 유실되면 같은 요청 ID의 결과를 조회합니다. MES가 저장을 확인할 때까지 이벤트를 로컬에 보관해 재전송하고, 중복과 내용 충돌을 구분합니다.
- **공통 통신 규격.** 장치 명령·상태·응답을 주고받는 공용 C# 타입과 MQTT 메시지 예제를 정리했습니다.

## 공정 흐름

```text
공급 → 주 벨트 → CAM1 다이 검사 → CAM3 위치·각도 확인 → 로봇 분기
  OK      → A/B 팔레트 적재 → AGV 반출
  NG      → 보조 벨트 → CAM2 위치 확인 → 불량 다이 마킹 → 수거
  UNKNOWN → 보조 벨트 → 수거·기록
```

| 폴더 | 구성 |
| --- | --- |
| [line_controller](line_controller/) | C# .NET 8 라인 제어, MQTT·USB 시리얼 연동, 모의 장치 |
| [contracts](contracts/) | 공용 메시지 타입과 MQTT 예제 |
| [firmware](firmware/) · [inspection](inspection/) · [robot_teach](robot_teach/) · [marking](marking/) | Arduino 공급·이송 제어, 비전 검사, 로봇·CAM3, 플로터 마킹 |
| [mes](mes/) · [agv](agv/) · [wpf_hmi](wpf_hmi/) | MES, AGV 배차·운반, WPF 운전 화면 |
| [tests/line_integration](tests/line_integration/) | R1과 모의 장치 간 MQTT 통합 시험 |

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

