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

## 주요 사양

| 항목 | 값 | 근거 |
|---|---|---|
| 스톱워치 · 시계 분해능 | 10 ms | `tick_gen_100hz` : 100 MHz / 1,000,000 |
| SR04 거리 | 0 ~ 511 cm (9비트), 1 cm | `distance = floor(echo_us / 58)` |
| SR04 측정 간격 · 타임아웃 | 최소 60 ms · 36 ms | `MIN_PERIOD_US` · `TIMEOUT_TICKS` |
| DHT11 측정 간격 · 단계 타임아웃 | 최소 1 s · 150 µs | `MIN_PERIOD_US` · `TIMEOUT_US` |
| UART | 9600 bps, 8N1, 16× 오버샘플 | `F_COUNT = 100e6 / (9600 × 16) = 651` |
| RX · TX FIFO 깊이 | 16 · 4 바이트 | `fifo #(.DEPTH(16))` |

## 검증

`SR04_sensor` 를 실제 보드 파라미터 그대로(100 MHz · 60 ms · 36 ms) 시뮬레이션했습니다.
센서를 task 로 모델링해 **trigger 하강 200 µs 뒤 `거리 × 58 µs` 동안 echo 를 High** 로 만들고,
`check()` task 가 기댓값과 자동으로 대조합니다.

**PASS 14 / FAIL 0** (xsim, 시뮬레이션 시간 약 585 ms)

| TC | 시나리오 | 기대 동작 |
|---|---|---|
| TC1 | 리셋 직후 | IDLE, distance 0, trigger 0 |
| TC2 | echo 580 µs | 10 cm, trigger ≥ 10 µs |
| TC3 | echo 5,800 / 23,142 µs | 100 cm / 399 cm |
| TC4 | DISTANCE 중 start 재입력 | 무시하고 30 cm 유지 |
| TC5 | 60 ms 이내 start | 거부 |
| TC6 | echo 무응답 | 36 ms 뒤 IDLE, 0 |
| TC7 | echo 38 ms | DISTANCE 타임아웃, 0 |
| TC8 | echo High 고정 | start 거부 |

정상 동작뿐 아니라 **거부·타임아웃·무응답 같은 실패 경로를 같은 수의 케이스로 확인**했습니다.
측정 간격 제한과 타임아웃은 파형을 눈으로 보는 방식으로는 판정하기 어려워 자동 판정으로 넘겼습니다.

→ [`tb/tb_sr04_top.v`](https://github.com/kospher123-sys/verilog_claude/blob/main/showcase/sensor_uart_system/tb/tb_sr04_top.v) · [SR04 시뮬레이션 분석](https://github.com/kospher123-sys/verilog_claude/blob/main/showcase/sensor_uart_system/docs/SR04_시뮬레이션_발표.md)

## 한계 — 검증되지 않은 범위

**이 프로젝트에서 테스트벤치가 있는 블록은 `SR04_sensor` 하나뿐입니다.**
`uart_rx/tx`, `fifo`, `ascii_decoder`, `dht11_controller`, 스톱워치 · 시계,
`reset_controller`, 그리고 `integrated_system_top` 통합 동작은 보드에서 눈으로 확인했을 뿐
시뮬레이션 근거가 없습니다. ILA 등 보드 실측 자료도 없습니다.

검증계획 문서에 **[미확인]** 으로 표시해 두고, 코드를 다시 읽어 검토 후보 15개(A ~ O)를
따로 뽑았습니다 — 판정 질문까지 적고 아직 판정하지 않은 상태입니다.

| ID | 관찰된 사실 | 판정할 질문 |
|---|---|---|
| A | `btn_debounce` · `fnd_controller` 가 **로직으로 만든 펄스를 다른 블록의 클럭으로** 사용 | 제약 없는 생성 클럭 → 타이밍 분석 누락? clock enable 이 맞는가 |
| B | `uart_rx` 에 2-FF 동기화 · Start 중앙 재확인 · Stop 비트 검사 없음 | 글리치가 가짜 바이트를 만드는가 |
| C | `fifo` 가 full 에서 쓰기를 버리고 오버플로 표시가 없음 | DHT11 문자열 전송 중 RX FIFO(16) 가 넘치는가 |
| G | `reset_controller` 가 리셋 레지스터를 **negedge** 에서 갱신 | posedge→negedge 반주기(5 ns) 경로가 생기는가 |

→ 전체 15개: [설계사양 · 검증계획 §8](https://github.com/kospher123-sys/verilog_claude/blob/main/showcase/sensor_uart_system/docs/설계사양_검증계획.md)

**A 와 B 는 이후 프로젝트에서 실제로 고쳤습니다.**
A 는 [RV32I + APB](../02-rv32i-apb-soc) 에서 분주 클럭 대신 **enable 신호** 방식으로,
B 는 같은 프로젝트의 GPIO 입력에서 **2-FF 동기화기**를 넣는 것으로 정리했습니다.

## 배운 점

- 블록이 19개가 되자 **top 에서의 배선 자체가 설계 작업**이 됐습니다. 모듈 분할 기준을
  먼저 정하지 않으면 top 이 감당이 안 됩니다.
- 센서 데이터시트의 타이밍 규격을 FSM 상태 전이로 옮기는 과정이 설계의 대부분이었습니다.
- **동작하는 것과 검증된 것은 다릅니다.** 보드에서 잘 돌아갔지만 근거가 있는 블록은
  하나뿐이었고, 그 차이를 메우려고 다음 프로젝트부터 TB 를 먼저 쓰기 시작했습니다.
