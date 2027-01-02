# RV32I + AMBA APB — 멀티 사이클 확장과 SoC 구성

| | |
|---|---|
| 언어 · 도구 | SystemVerilog · C · VCS / Verdi · Vivado |
| 보드 | Basys-3 |
| 상태 | **팀 프로젝트 발표 완료** (2026-12-29) — Completer 6종 SoC |
| 코드 | [20261216_rv32i_multi](https://github.com/kospher123-sys/verilog_claude/tree/main/20261216_rv32i_multi) · [20261217_rv32i_m_apb](https://github.com/kospher123-sys/verilog_claude/tree/main/20261217_rv32i_m_apb) · [20261222_rv32i_apb](https://github.com/kospher123-sys/verilog_claude/tree/main/20261222_rv32i_apb) · [20261223_rv32i_apb_soc](https://github.com/kospher123-sys/verilog_claude/tree/main/20261223_rv32i_apb_soc) |

단일 사이클 CPU를 멀티 사이클로 재설계하고, CPU와 메모리 사이에 **APB 버스**를 넣어
주변장치를 주소로 선택하는 구조로 확장한 작업입니다.

---

## 1단계 — 멀티 사이클 재설계

같은 명령어 집합을 `FETCH → DECODE → EXECUTE → MEM → WB` 5상태 FSM으로 재설계했습니다.
단일 사이클 대비 임계 경로는 짧아지지만 명령어당 사이클 수가 늘어나는 교환 관계를
직접 비교했습니다.

![멀티 사이클 블록도](img/block_diagram_multi.png)

## 2단계 — APB 버스 삽입

지금까지 CPU는 `data_mem`과 직접 배선돼 있었습니다. 그 사이에 버스를 넣어
**주변장치 여러 개를 주소로 골라 쓰는 구조**로 바꿨습니다.

![APB 구성 블록도](img/block_diagram_apb.png)

| 추가 · 변경 | 내용 |
|---|---|
| `apb_requester.sv` | 신규 — FSM + 주소 디코더 + 8:1 먹스 |
| `apb_data_mem.sv` | 신규 — `data_mem`을 APB Completer 포트로 교체 |
| `apb_gpo.sv` / `apb_gpi.sv` | 출력 · 입력 GPIO Completer |
| `rv32i_control_unit.sv` | `dwe` 제거, `wreq`/`rreq` 추가. **`MEM` 상태가 `READY`를 기다리도록 변경** |
| 전체 | 리셋을 `rst`(active-high) → `rst_n`(active-low)으로. APB `PRESETn`과 맞춤 |

역할 이름은 AMBA 5 APB의 **Requester / Completer**를 사용했습니다 (예전 문서의 Master / Slave에 대응).

## 3단계 — 보드 동작

VCS에서 Vivado로 옮겨 Basys-3에 올리고, C로 작성한 프로그램이 버스를 거쳐
스위치를 읽고 LED를 제어하는 것을 확인했습니다.

```c
volatile unsigned int *gpo_ddr = (volatile unsigned int *)0x20000000u;
volatile unsigned int *gpo_odr = (volatile unsigned int *)0x20000004u;
volatile unsigned int *gpi_ddr = (volatile unsigned int *)0x20001000u;
volatile unsigned int *gpi_idr = (volatile unsigned int *)0x20001004u;

*gpo_ddr = 0xFF;            // 8핀 전부 출력
*gpi_ddr = 0xFF;            // 8핀 전부 입력

while (1) {
    read_sw  = *gpi_idr;    // 스위치 읽기
    *gpo_odr = read_sw;     // LED 에 그대로
    delay_ms(500);
    *gpo_odr = 0x00;
    delay_ms(500);
}
```

→ 전체 소스: [sw/gpio_blink.c](https://github.com/kospher123-sys/verilog_claude/tree/main/20261222_rv32i_apb/sw/gpio_blink.c)

## 보드 동작

스위치로 동작 모드를 바꿉니다. 셋 다 같은 비트스트림입니다.

| Mode 1 — GPIO LED | Mode 2 — FND 카운터 | Mode 3 — UART 루프백 |
|---|---|---|
| ![GPIO LED](img/mode1_gpio_led.gif) | ![FND 카운터](img/mode2_fnd_counter.gif) | ![UART 루프백](img/mode3_uart_loopback.gif) |
| 스위치 입력이 LED 에 실시간 반영 | 10000 카운터 · 리셋 입력 · 부팅 LED 와 FND 초기화 | 4바이트 일괄 송신 · 1글자씩 송신 · 미등록 문자 소등 |

Mode 3 의 **미등록 문자 소등**은 ASCII 변환 테이블에 없는 코드가 들어왔을 때의 동작입니다.
FND 에 쓰레기 값을 띄우는 대신 해당 자리를 끄도록 정했습니다.

## 4단계 — 팀 프로젝트 SoC (4인, 2026-12-29 발표)

Completer 를 **6개**로 늘려 SoC 를 구성했습니다.
4인 팀 프로젝트이고, **제가 맡은 것은 FND 입니다.**

| 담당 | 내용 |
|---|---|
| CPU · APB | 멀티사이클 CPU 검증, APB 프로토콜 |
| GPIO | 양방향 GPIO 설계 · 검증, `rv32i_top` 통합 |
| **FND** | **Controller 설계, 4-Digit 표시 제어 · 검증 — 제 담당** |
| UART · FIFO | TX/RX 및 FIFO 설계 · 검증 |

| PSELx | 주소 | 모듈 | 보드 |
|---|---|---|---|
| 0 | `0x1000_0000` | `apb_data_mem` | RAM 256 B |
| 1 · 2 | `0x2000_0000` · `0x2000_1000` | `apb_gpo` · `apb_gpi` | LD0~7 · SW0~7 |
| 3 | `0x2000_2000` | `apb_gpio` | LD8~11 · SW8~11 |
| **4** | **`0x2000_3000`** | **`fnd_controller`** | **7-segment** |
| 5 | `0x2000_4000` | `apb_uart` | PC 터미널 |

### 담당 — FND Controller

```
fnd_controller
├── reg_file          APB 레지스터 (DDR · ODR)
├── dp_control_unit   DP 위치 · 점멸
├── fnd_timebase      #(DIV, SCANS) 스캔 타이밍
├── decoder_2x4       자릿수 선택 → fnd_com
├── mux_4x1           ascii 32bit 중 현재 자릿수
└── ascii_BCD         ASCII → 7-seg 폰트
```

**앞선 Completer 와 성격이 다릅니다.** GPO 는 `ODR` 값을 핀에 그대로 꽂아
버스 쓰기 한 번이 핀 출력 한 번입니다. FND 는 ASCII 를 받아 **자릿수를 돌아가며
폰트로 바꿔 계속 뿌립니다** — 버스 쓰기가 멈춰도 출력은 돌아가는,
**상태를 가진 첫 Completer** 였습니다.

- `ODR` 4워드를 내부에서 16바이트로 저장하고 각 워드를 4자리(`AN3`~`AN0`)에 매핑
- `DDR` 한 워드에 **표시 세트 · DP 위치 · 점멸 · 전체 소등**을 모음
  (`dp_control = {DDR[31], DDR[6:2]}`) — 레지스터를 늘리지 않으려는 선택
- 입력을 BCD 가 아닌 **ASCII** 로 잡아 숫자(`0~9`)·문자(`A~F`)와
  7세그먼트에서 구분되는 `H` · `L` · `P` · `U` 를 같은 경로로 처리

```systemverilog
parameter DIV   = 125_000,  // 10 at tb
parameter SCANS = 200       // 4 at tb
```

실제 스캔 주기로는 회귀 시뮬레이션이 끝나지 않아 **TB 용으로 시간을 압축**하는
파라미터를 설계 단계에서 넣었습니다. 이 블록의 UVM 검증 환경은
[검증 프로젝트](../04-systemverilog-verification)에 정리했습니다 —
**같은 블록을 설계하고 직접 검증해 검사 13,029건, 불일치 0건**을 확인했습니다.

## 5단계 — 타이밍 수렴 : setup 슬랙 위반

통합 후 구현에서 **100 MHz(10 ns) 제약에 WNS −0.005 ns**, 끝점 하나가 타이밍을 못 맞췄습니다.

### 그냥 넘기지 않은 이유

−0.005 ns 는 보드에서 당장 오동작하지 않을 수도 있습니다.
다만 **온도 · 공정 편차나 ROM 내용 변경만으로 음수가 더 커집니다** — 재현을 보장할 수 없습니다.

### 원인 — 경계 레지스터가 없었다

위반 경로가 이랬습니다.

```
PC 출력 → 명령어 ROM → 디코드 → 레지스터 읽기 → ALU → WB 먹스 → 레지스터 쓰기
```

**멀티사이클 CPU인데 이 경로만 단일 사이클처럼 묶여 있었습니다.**
인출(IF)과 실행(ID/EX) 사이에 레지스터가 없어, PC 가 바뀌면 명령어부터 뒤쪽 전부가 다시 계산됩니다.

리포트에서 두 가지를 더 확인했습니다.

| 확인 | 수치 | 뜻 |
|---|---|---|
| **route 지배** | 9.779 ns 중 **7.271 ns (74.4 %)** 가 배선 지연 | 로직을 줄여도 효과가 작다. **경로를 끊어야 한다** |
| **ROM 이 LUT 합성** | BRAM 으로 추론되지 않음 | ROM 내용만 바뀌어도 게이트 · 배치 · 배선이 달라진다 |

### 해결 — 명령어 레지스터(IR) 추가

32비트 IR(`instr_q`)과 `fetch_en` 을 넣어 **인출 결과를 담고, 뒤쪽은 `instr_q` 를 보게** 했습니다.

### 결과

같은 `.rom`(217 명령어)으로 전 · 후를 각각 합성 · 구현해 비교했습니다.

| | 전 | 후 |
|---|---|---|
| WNS | **−0.005 ns** (위반 1건) | **+0.121 ns** (위반 0건) |
| Slice LUT · FF (합성) | 11,796 · 2,701 | 11,800 · 2,703 (**+4 · +2**) |
| Slice LUT · FF (구현) | 11,739 · 2,738 | 11,732 · 2,742 (**−7 · +4**) |
| route 비중 | 74 % | 59 % |

→ 리포트 원본: [수정 전](https://github.com/kospher123-sys/verilog_claude/tree/main/20261223_rv32i_apb_soc/docs/timing/before) · [수정 후](https://github.com/kospher123-sys/verilog_claude/tree/main/20261223_rv32i_apb_soc/docs/timing/after)

세 가지를 읽었습니다.

- **자원이 거의 안 늘었는데 슬랙만 좋아졌습니다.** 합성 기준 LUT +4 · FF +2,
  구현 기준으로는 LUT 가 오히려 7 줄었습니다 — 로직을 줄인 게 아니라 **경로 구조가 바뀐 것**입니다.
- **route 비중이 74 → 59 %.** 배치 운이었다면 이 비중이 한 방향으로 움직이지 않습니다.
- **logic level 은 늘었는데 빨라졌습니다.** 새 경로 20 레벨 중 12 개가 `CARRY4`(레벨당 0.114 ns) —
  **logic level 수는 지연의 대리 지표가 아닙니다.**

> 멀티사이클로 재설계할 때 "단계를 나눴다"고 생각했지만, **인출과 실행 사이에는 경계가 없었습니다.**
> 시뮬레이션에서는 드러나지 않고 구현 리포트에서만 보이는 종류의 문제였습니다.

## 배운 점

- **`volatile`이 없으면 동작하지 않습니다.** 컴파일러는 `*gpo_odr = 0xA5;` 다음에
  `*gpo_odr = read_sw;`가 오면 앞의 대입을 지워도 된다고 판단합니다. 주변장치 레지스터는
  **쓰는 행위 자체가 동작**이라 한 번도 빠뜨리면 안 됩니다. `delay_ms`의 루프 변수도
  마찬가지로, `volatile`이 없으면 빈 루프가 통째로 사라집니다.
- **하드웨어의 메모리 맵과 C 코드의 상수가 어긋나면 아무 일도 일어나지 않습니다.**
  오류도 나지 않습니다. 하드웨어와 소프트웨어가 같은 약속을 공유해야 한다는 것을
  주소 하나로 체감한 단계였습니다.
- CPU에 버스를 붙이면서 제어 FSM이 **외부의 `READY`를 기다려야 한다**는 점이
  설계에서 가장 크게 바뀐 부분이었습니다. 버스는 응답 시점을 CPU가 통제할 수 없습니다.
- **합성·구현 리포트는 시뮬레이션이 못 보는 것을 봅니다.** 멀티사이클 CPU 가 파형상
  정상 동작했지만, 인출과 실행 사이에 경계 레지스터가 없다는 사실은 타이밍 리포트에서만
  드러났습니다. 수치의 근거를 따라가는 일(route 비중, 자원 증감)이 원인 판정의 전부였습니다.
- **버스가 생기면 Completer 는 더 이상 핀에 값을 꽂는 장치가 아닙니다.** FND 는 버스 쓰기
  한 번을 받아 그 뒤로 계속 출력을 돌립니다. 레지스터 맵이 곧 그 장치의 사용 설명서이고,
  그것을 정하는 일이 설계의 절반이었습니다.
