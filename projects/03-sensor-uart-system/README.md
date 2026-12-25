# 센서 · UART 통합 시스템 (Basys-3)

| | |
|---|---|
| 언어 · 도구 | Verilog · Vivado / xsim |
| 보드 | Basys-3 (xc7a35tcpg236-1) |
| Top module | `integrated_system_top` — 아래 19개 블록 |
| RTL | 24개 파일 (module 정의 40개) |
| 코드 · 전체 자료 | [verilog_claude / showcase/sensor_uart_system](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/sensor_uart_system) |

스톱워치/시계 + 초음파(HC-SR04) + 온습도(DHT11) + UART 양방향 통신을
**하나의 top module로 통합**한 프로젝트입니다.
버튼·스위치로도, UART 명령으로도 같은 기능을 제어할 수 있습니다.

---

## 인터페이스

| 방향 | 신호 | 설명 |
|---|---|---|
| in | `clk`, `rst`(BTNC) | 100MHz 클럭, 리셋 |
| in | `btnR/L/U/D`, `sw[15:0]` | 버튼 4개, 모드 선택 스위치 |
| in / out | `echo` / `trigger` | HC-SR04 초음파 센서 |
| inout | `dht11_io` | DHT11 온습도 센서 (단선 양방향) |
| in / out | `rx` / `tx` | UART |
| out | `fnd_com[3:0]`, `fnd_font[7:0]`, `led[2:0]` | FND 4자리, 상태 LED |

## 구조

![블록 다이어그램](img/block_diagram.svg)

`integrated_system_top`이 19개 블록을 묶습니다 — 리셋 컨트롤러와 입력 필터, 버튼 디바운스,
전체 모드를 조정하는 `integrated_control_unit`, 스톱워치 FSM과 데이터패스, 시계 FSM과
설정 모드 데이터패스, 랩타임, FND 시분할 출력, 센서 모듈과 UART 송수신·ASCII 디코더입니다.

→ 전체 블록 계층과 인터페이스 표: [showcase/sensor_uart_system/README.md](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/sensor_uart_system)

## 설계에서 다룬 문제

**센서별 타이밍 차이.** HC-SR04는 echo 펄스 폭을 마이크로초 단위로 측정해야 하고,
DHT11은 단선 양방향 프로토콜의 수십 마이크로초 구간을 구분해야 합니다.
공통 클럭에서 각 모듈이 필요한 틱을 따로 생성하도록 분주 모듈을 분리했습니다
(`baud_tick_gen_sr04`, `baud_tick_gen_dht11`).

**두 가지 제어 경로.** 버튼 입력과 UART 명령이 같은 기능을 제어해야 해서,
`integrated_control_unit`이 두 소스를 받아 모드를 조정하는 구조로 분리했습니다.

**속도 차이.** 센서 측정 주기와 UART 전송 시간이 맞지 않아 `fifo`를 사이에 두었습니다.

## 검증

SR04 모듈은 시뮬레이션으로 echo 펄스 폭 → 거리 변환을 단계별로 분석하고 발표 자료로 정리했습니다.

→ [설계사양 · 검증계획](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/sensor_uart_system/docs) · [SR04 시뮬레이션 분석](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/sensor_uart_system/docs)

## 배운 점

- 블록이 19개가 되자 **top에서의 배선 자체가 설계 작업**이 됐습니다. 모듈 분할 기준을
  먼저 정하지 않으면 top이 감당이 안 됩니다.
- 센서 데이터시트의 타이밍 규격을 FSM 상태 전이로 옮기는 과정이 설계의 대부분이었습니다.
