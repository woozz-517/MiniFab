<h1 align="center">🏭 MiniFab — C#·WPF 기반 웨이퍼 모형 검사·분류 라인 통합 제어 시스템</h1>

<p align="center"><img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MQTT" src="https://img.shields.io/badge/MQTT-660066?style=flat&amp;logo=mqtt&amp;logoColor=white"> <img alt="WPF" src="https://img.shields.io/badge/WPF-165A91?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-135879?style=flat&amp;logo=sqlite&amp;logoColor=white"></p>

<p align="center">2026.11 – 2026.12 · 7인 팀 · C# 라인 컨트롤러 및 장비 연동</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">운전 기록</a> · <a href="#run">실행</a></p>

카메라가 웨이퍼 모형을 검사하면 로봇팔이 정상품은 팔레트로, 불량품은 마킹용 벨트로 옮깁니다. 저는 각 웨이퍼의 위치와 검사 결과를 추적하고 **다음 웨이퍼의 투입 시점을 결정하는 C# 라인 컨트롤러**를 개발했습니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo"><img src="docs/images/demo-preview.jpg" alt="MiniFab 시연 영상 재생 · WPF 운전 화면과 실제 검사 라인에서 웨이퍼를 연속 공급하는 장면" width="640"></a><br>
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo"><strong>▶ YouTube에서 전체 시연 보기 · 08:39</strong></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo&amp;t=103s">01:43 웨이퍼 연속 공급</a> ·
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo&amp;t=137s">02:17 AGV 팔레트 교체</a> ·
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo&amp;t=175s">02:55 불량 판정과 마킹</a> ·
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo&amp;t=466s">07:46 MES 생산 실적</a>
</p>

<table>
<tr>
<td width="50%" align="center"><a href="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/minifab-line-overview.jpg"><img src="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/minifab-line-overview.jpg" alt="공급기부터 적재 팔레트까지의 전체 배치" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/inspection-line.jpg"><img src="docs/images/inspection-line.jpg" alt="검사 벨트와 로봇팔, AGV 반출 경로" width="100%"></a></td>
</tr>
<tr><td align="center">공급기부터 적재 팔레트까지의 전체 배치</td><td align="center">검사 벨트와 로봇팔, AGV 반출 경로</td></tr>
</table>

[설비 근접 사진](docs/images/line-equipment.jpg) · [장비 없이 모의 운전하기](#run)

| 검사 결과 | 로봇이 웨이퍼를 보내는 곳 | 후속 동작 |
| --- | --- | --- |
| 정상 · OK | A/B 팔레트 | 적재 후 AGV로 팔레트 반출 |
| 불량 · NG | 보조 벨트 | 마킹용 카메라로 위치를 확인하고 불량 다이를 마킹한 뒤 수거 |
| 판정 불가 · UNKNOWN | 보조 벨트 | 마킹을 생략하고 수거 이력 기록 |

<a name="role"></a>

## 👨‍💻 담당 업무

주 벨트에서 한 장을 검사하는 동안 보조 벨트에서는 다른 한 장에 마킹을 할 수 있습니다. 라인 컨트롤러에서 웨이퍼마다 `cycleId`를 부여해 각 웨이퍼의 위치와 판정, 장비 응답을 구분했습니다.

- [웨이퍼 추적](line_controller/Domain/ActiveWaferTracker.cs)과 [연속 공급](line_controller/Application/IntegratedConcurrentFeed.cs) 로직에서 구간별로 웨이퍼가 있는지, 로봇이 어떤 작업을 하는지 확인합니다.
- [MQTT 메시지 규격](contracts/)을 정리해 [WPF 운전 화면](line_controller/Application/IntegratedWpf.cs)에 명령의 접수·완료·실패 상태를 전달했습니다.
- 공급기와는 [USB 시리얼](line_controller/Infrastructure/Serial/IntegratedSerialR2.cs)로 통신합니다. 생산 이력은 로컬에 먼저 저장하고, MES의 저장 응답이 없는 이력만 [같은 이벤트 ID로 재전송](line_controller/Application/IntegratedMesStorage.cs)합니다.

<a name="history"></a>

### 🔗 주요 기능과 PR

| 기능 | 변경 내용 | 팀 저장소 |
| --- | --- | --- |
| 웨이퍼 동시 운전 | 검사·적재·마킹 중인 웨이퍼를 구분하고 다음 구간이 비면 이송 | [PR #103](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/103) |
| AGV 팔레트 교체 | 한쪽 팔레트를 교체하는 동안 반대편에 빈칸이 있으면 적재 계속 | [PR #171](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/171) |
| 공급 중단 복구 | 앞 웨이퍼를 제거한 뒤 남은 공급 건의 복구 절차를 WPF에 순서대로 표시 | [PR #178](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/178) |
| 연속 공급 지연 개선 | 로봇이 카메라를 가리는 동안 다음 공급에 쓸 빈칸 정보를 유지 | [PR #180](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/180) |

[woozz517](https://github.com/woozz517) 작성 커밋 · [라인 컨트롤러와 MQTT 통합 시험](https://github.com/smlee11-hash/Moble-Final-Team-Project/commit/476683458cfb082534d5034c57d8bbd72953ba96) · [웨이퍼별 MES 기록](https://github.com/smlee11-hash/Moble-Final-Team-Project/commit/544609e9a96bd70468b0f857fb6aa3f763930f96)

[병합된 PR 전체 보기](https://github.com/smlee11-hash/Moble-Final-Team-Project/pulls?q=is%3Apr+is%3Amerged+author%3Awoozz517)

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 공정과 제어 구조

![C# 라인 제어기와 공급기, 검사 카메라, 로봇팔, 마킹 장치, AGV 및 MES 사이의 명령과 상태 신호](docs/images/line-controller-communication.png)

다이 검사 카메라는 웨이퍼의 다이를 검사하고 위치 카메라는 로봇이 웨이퍼를 집는 위치와 팔레트의 빈칸을 확인합니다. 라인 제어기는 [로봇 명령 번호](line_controller/Application/IntegratedDevices.cs#L151-L161)로 응답을 해당 웨이퍼에 연결합니다.

### 로봇이 웨이퍼를 들었는데도 다음 공급이 멈춘 이유

[연속 공급 시연](https://www.youtube.com/watch?v=eWcBXXi4GRo&t=103s)에서는 로봇이 웨이퍼를 들어 올리면 다음 웨이퍼가 나옵니다. 라인 제어기는 로봇이 복귀하기 전에 [픽업 신호](line_controller/Application/IntegratedConcurrentFeed.cs#L45-L119)를 받으면 다음 웨이퍼를 공급할 수 있는지 확인합니다.

실물 운전 중에는 팔레트에 자리가 있는데도 공급이 보류됐습니다. 로그를 따라가 보니 위치 카메라가 마지막으로 빈칸을 확인한 뒤 로봇이 웨이퍼를 들기까지 **9.42초**가 걸린 사례가 있었습니다. 그사이 빈칸 정보의 유효 시간인 7초가 지나 있었습니다.

이 지연을 줄이기 위해 다음 웨이퍼를 공급할 때와 실제로 적재할 때의 판단 기준을 나눴습니다.

- **다음 웨이퍼 공급** · [픽업 명령을 등록한 시점부터](line_controller/Application/IntegratedRobotState.cs#L71-L93) 빈칸 후보를 최대 20초간 유지합니다. 칸이 찼거나 팔레트가 없어졌다는 보고가 오면 바로 취소합니다.
- **정상 웨이퍼 적재** · [로봇에 적재 작업을 요청하기 전](line_controller/Application/IntegratedDevices.cs#L442-L453)에 위치 카메라의 유효한 빈칸 정보를 다시 확인하고 자리를 예약합니다.

### 공급기 응답이 끊겼을 때

공급기가 이미 웨이퍼를 내보낸 상태에서 공급 명령을 한 번 더 보내면 두 장이 연달아 나올 수 있습니다. 응답 시간이 초과되면 [새 조회 ID로 원래 공급 명령의 실행 결과를 확인](line_controller/Infrastructure/Serial/IntegratedSerialR2.cs#L47-L62)합니다. 공급 완료와 공급기 준비 상태가 모두 확인돼야 다음 투입을 허용합니다.

<a name="checks"></a>

## 🧪 운전 기록과 모의 시험

실물 라인에서는 주 벨트와 보조 벨트에 웨이퍼가 한 장씩 있을 때 두 장의 위치와 판정을 동시에 추적했습니다. [MQTT 모의 시험](tests/line_integration/Program.cs#L1824-L1878)에서는 픽업 요청 8초 뒤에 `AT_PICK_ABOVE` 신호가 도착하면 다음 공급을 허용하고, 21초 뒤에 도착하거나 팔레트가 사라지면 공급을 보류하는 동작을 확인했습니다.

<details>
<summary>실물 운전 로그의 측정 구간과 추가 시험</summary>

2026년 12월 9일 MQTT 로그에서 웨이퍼 6장의 `cycleId`별로 [공급기 출구 통과](line_controller/Application/IntegratedLine.cs#L733)와 [검사 결과 기록](line_controller/Application/IntegratedDevices.cs#L319) 시각을 비교했습니다. 벨트 이송을 포함해 평균 4.43초가 걸렸습니다. 이 구간은 적재·수거 전에 끝나므로 라인 전체의 처리량을 나타내지는 않습니다.

이 운전에서 정상 1장, 불량 4장, 판정 불가 1장이 기록됐습니다. 불량 4장은 수거했지만 마킹 결과는 확인되지 않았고, 판정 불가 1장은 도착 신호가 없어 운전을 보류했습니다.

[신호 순서와 중복 공급 시험](tests/line_integration/Program.cs#L1716-L1761) · [WPF 현장 설정 시험](wpf_hmi/tests/WpfHmi.Tests/FieldSettingsTests.cs) · [실행 방법](#run)

</details>

### 🗂️ 코드 구성

| 구성 | 기술과 용도 |
| --- | --- |
| [line_controller](line_controller/) · [contracts](contracts/) | C# · .NET 8 기반 상태 관리, MQTT 메시지와 시리얼 통신 |
| [inspection](inspection/) · [marking](marking/) · [agv](agv/) | 영상 검사, 마킹 장치, 팔레트 이송 |
| [wpf_hmi](wpf_hmi/) · [mes](mes/) | WPF 운전 화면과 생산 이력 관리, SQLite 저장 |

<a name="run"></a>

## 🚀 라인 컨트롤러 모의 실행

**권장 환경** · Windows x64, .NET 10 SDK, .NET 8 데스크톱 런타임

라인 컨트롤러는 `net8.0`을 대상으로 합니다. SDK `8.0.428`에서는 빌드가 실패했고, SDK `10.0.403`에서 모의 운전과 통합 시험을 확인했습니다.

저장소 루트에서 PowerShell을 열고 다음 명령을 실행합니다.

```powershell
dotnet run --project ./line_controller -- --wafer-demo
dotnet run --project ./line_controller -- --multi-wafer-demo
```

다장 공급 조건은 로컬 MQTT 브로커와 모의 장치를 띄우는 통합 시험으로 확인할 수 있습니다.

```powershell
dotnet build ./line_controller
dotnet run --project ./tests/line_integration -- ./line_controller/bin/Debug/net8.0/LineController.dll --pickup-clearance-only
```

설정 시험은 Windows에서 실행합니다.

```powershell
dotnet test ./wpf_hmi/tests/WpfHmi.Tests/WpfHmi.Tests.csproj --filter "FullyQualifiedName~FieldSettingsTests"
```

실제 장비 구성에는 브로커 주소, 시리얼 포트, 카메라 보정값, 로봇 티칭값이 필요합니다. 장비별 설정 예시는 소스 폴더에서 확인할 수 있습니다.

소스는 2026년 12월 13일 팀 저장소 커밋 `1eb43ea`를 기준으로 합니다.
