<h1 align="center">🏭 MiniFab</h1>

<p align="center"><strong>웨이퍼 모형 자동 검사·분류 라인</strong></p>

<p align="center"><img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MQTT" src="https://img.shields.io/badge/MQTT-660066?style=flat&amp;logo=mqtt&amp;logoColor=white"> <img alt="WPF" src="https://img.shields.io/badge/WPF-165A91?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-135879?style=flat&amp;logo=sqlite&amp;logoColor=white"></p>

<p align="center">2026.11 – 2026.12 · 7인 팀 · C# 라인 컨트롤러 및 장비 연동</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">검증</a> · <a href="#run">실행</a></p>

MiniFab은 웨이퍼 모형을 자동으로 공급하고, 검사 결과에 따라 적재하거나 불량 위치를 표시하는 라인입니다. **원판별 판정과 현재 위치를 따로 추적**해 앞선 원판이 마킹 중일 때도 빈 구간에 다음 원판을 투입할 수 있습니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo"><img src="docs/images/demo-preview.jpg" alt="MiniFab 시연 영상 재생 · WPF 운전 화면과 실제 검사 라인에서 원판을 연속 공급하는 장면" width="640"></a><br>
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo"><strong>▶ YouTube에서 전체 시연 보기 · 08:39</strong></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=eWcBXXi4GRo&amp;t=103s">01:43 원판 연속 공급</a> ·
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

| 검사 결과 | 로봇이 원판을 보내는 곳 | 후속 동작 |
| --- | --- | --- |
| 정상 · OK | A/B 팔레트 | 적재 후 AGV로 팔레트 반출 |
| 불량 · NG | 보조 벨트 | CAM2로 위치를 확인하고 불량 다이를 마킹한 뒤 수거 |
| 판정 불가 · UNKNOWN | 보조 벨트 | 마킹을 생략하고 수거 이력 기록 |

<a name="role"></a>

## 👨‍💻 담당 업무

라인 컨트롤러 **R1**을 맡았습니다. 카메라가 보낸 판정과 장비의 응답을 같은 원판에 연결하고 다음 동작을 결정합니다.

| 담당 영역 | 구현 내용 | 코드 |
| --- | --- | --- |
| 공정 제어 | 원판마다 처리 ID를 발급하고 구간 점유 상태에 따라 최대 3장을 동시에 추적 | [상태 추적](line_controller/Domain/ActiveWaferTracker.cs) · [연속 공급](line_controller/Application/IntegratedConcurrentFeed.cs) |
| 장비 통신 | MQTT 메시지 규격을 정리하고 WPF 운전 명령의 접수·완료·실패를 회신. 공급기는 USB 시리얼로 제어 | [메시지 규격](contracts/) · [WPF 연동](line_controller/Application/IntegratedWpf.cs) |
| 장애 복구 | 공급 결과가 불확실하면 기존 명령을 조회하고, MES 저장 확인 전까지 생산 이벤트를 로컬에 보관 | [공급기 통신](line_controller/Infrastructure/Serial/IntegratedSerialR2.cs) · [MES 저장](line_controller/Application/IntegratedMesStorage.cs) |

<a name="history"></a>

### 🔗 팀 저장소 개발 이력

팀 개발 계정 [woozz517](https://github.com/woozz517) · [병합된 PR 전체 보기](https://github.com/smlee11-hash/Moble-Final-Team-Project/pulls?q=is%3Apr+is%3Amerged+author%3Awoozz517)

| 변경 내용 | 작성한 커밋 | 병합된 PR |
| --- | --- | --- |
| R1 라인 컨트롤러와 MQTT 통합 시험 추가 | [`4766834`](https://github.com/smlee11-hash/Moble-Final-Team-Project/commit/476683458cfb082534d5034c57d8bbd72953ba96) | [PR #4](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/4) |
| 로트 시작 조건 확인과 원판 동시 이송 모의 시험 | [`555639e`](https://github.com/smlee11-hash/Moble-Final-Team-Project/commit/555639e05c284b2a774f22ea296bff2b2e1a615f) | [PR #30](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/30) |
| 원판별 MES 기록과 AGV 교체 지연 경고 | [`544609e`](https://github.com/smlee11-hash/Moble-Final-Team-Project/commit/544609e9a96bd70468b0f857fb6aa3f763930f96) | [PR #33](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/33) |

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 공정과 제어 구조

```mermaid
flowchart LR
    H["WPF 운전 화면"] <-->|MQTT| L["R1 라인 컨트롤러"]
    L <-->|USB Serial| F["공급기"]
    L <-->|MQTT| V["검사 카메라"]
    L <-->|MQTT| R["로봇팔 · 마킹 · AGV"]
    L --> E["로컬 미확인 이벤트"]
    E --> M["MES"]
```

CAM1은 다이를 검사하고 CAM3는 픽업 위치와 팔레트 상태를 확인합니다. R1은 원판의 적재나 수거가 끝날 때 해당 처리 건을 닫습니다. 뒤늦게 도착한 응답이 다음 원판의 상태를 바꾸는 일을 막기 위해서입니다.

### 비움 신호가 늦게 도착하면

로봇이 현재 작업의 원판을 들어 올렸다는 `ABOVE` 신호를 보내면 픽업 위치에서 원판이 분리된 것으로 판단합니다. 이 신호가 없을 때는 로봇의 작업 상태와 CAM3의 비움 신호를 대조합니다. 예를 들어 이송 완료 후 뒤늦게 도착한 비움 신호가 이송 완료 전에 발생했다면, 완료 이후에 위치가 비었다는 근거로 쓰지 않습니다. [공급 조건 판정](line_controller/Application/IntegratedConcurrentFeed.cs#L96-L143)

[PR #168](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/168)에서 로봇이 원판을 들어 올린 시점에 다음 공급을 검토하도록 변경했습니다. 실물 운전 로그를 보니 CAM3가 팔레트 빈칸을 마지막으로 확인한 뒤 로봇이 원판을 들어 올릴 때까지 정상 원판은 9.42초, 불량 원판은 7.38초가 걸린 사례가 있었습니다. 두 경우 모두 기존 7초가 지나 빈칸 정보가 만료되면서 공급이 보류됐습니다.

[PR #180](https://github.com/smlee11-hash/Moble-Final-Team-Project/pull/180)에서는 **다음 공급을 판단할 때 쓰는 빈칸 후보만** 픽업 요청부터 최대 20초간 유지하도록 조정했습니다. 칸이 찼거나 팔레트가 없다는 보고가 오면 후보를 취소하고, 실제 적재 직전에는 최신 CAM3 결과로 빈칸을 다시 확인합니다.

### 공급 완료 응답이 사라지면

시간 초과 시점에는 이미 원판이 나왔을 수 있습니다. R1은 `FEED`를 다시 보내는 대신 같은 명령 ID로 결과를 조회합니다. **처리 완료와 공급기 준비 상태**가 모두 확인돼야 다음 단계로 진행합니다. MES 저장 응답이 유실된 경우에는 원래 이벤트 ID로 재전송해 중복과 내용 충돌을 구분합니다.

<a name="checks"></a>

## 🧪 검증과 한계

### 실물 라인에서 원판을 추적한 결과

2026년 12월 9일 실물 운전에서 [공급기 출구 통과](line_controller/Application/IntegratedLine.cs#L733)부터 [검사 결과 기록](line_controller/Application/IntegratedDevices.cs#L319)까지 **평균 4.43초**가 걸렸습니다. R1의 MQTT 로그에서 같은 `cycleId`를 가진 두 이벤트의 기록 시각을 비교했습니다.

| 확인 항목 | 실물 운전 로그 |
| --- | --- |
| `EXIT_IR` → `INSPECTION_RESULT` | 원판 6장 기준 최단 4.121초, 최장 4.695초 |
| CAM1 판정 | 정상 1장, 불량 4장, 판정 불가 1장 |
| 동시 추적 | 주 벨트와 보조 벨트에서 각각 1장씩, 최대 2장 확인 |

측정 구간에는 벨트 이송이 포함됩니다. 불량 4장은 수거했지만 마킹 결과는 확인되지 않았고, 판정 불가 1장은 도착 신호를 확인하지 못해 운전을 보류했습니다. 이 기록만으로는 3장 동시 운전의 처리량을 알 수 없습니다.

### 공개 코드로 재실행한 시험

| 시험 | 결과 | 확인한 동작 |
| --- | ---: | --- |
| [MQTT 모의 장치](tests/line_integration/Program.cs#L1716-L1878) | 8건 통과 | 신호 순서 변경 시 중복 공급 방지. 픽업 요청 8초 후 공급 허용, 21초 후 또는 팔레트 부재 시 공급 보류 |
| [WPF 설정](wpf_hmi/tests/WpfHmi.Tests/FieldSettingsTests.cs) | 4건 통과 | 기본·현장 환경 구분, 미입력 주소 차단, 로컬 설정 우선순위 확인 |

### 🗂️ 코드 구성

| 구성 | 기술과 용도 |
| --- | --- |
| [line_controller](line_controller/) · [contracts](contracts/) | C# · .NET 8 기반 상태 관리, MQTT 메시지와 시리얼 통신 |
| [inspection](inspection/) · [marking](marking/) · [agv](agv/) | 영상 검사, 마킹 장치, 팔레트 이송 |
| [wpf_hmi](wpf_hmi/) · [mes](mes/) | WPF 운전 화면과 생산 이력 관리, SQLite 저장 |

<a name="run"></a>

## 🚀 라인 컨트롤러 모의 실행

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

설정 시험은 Windows에서 실행합니다.

```powershell
dotnet test ./wpf_hmi/tests/WpfHmi.Tests/WpfHmi.Tests.csproj --filter "FullyQualifiedName~FieldSettingsTests"
```

실제 장비 구성에는 브로커 주소, 시리얼 포트, 카메라 보정값, 로봇 티칭값이 필요합니다. 장비별 설정 예시는 소스 폴더에서 확인할 수 있습니다.

소스는 2026년 12월 13일 팀 저장소 커밋 `1eb43ea`를 기준으로 합니다.
