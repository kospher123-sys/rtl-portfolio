# RV32I + AMBA APB — 멀티 사이클 확장과 SoC 구성

| | |
|---|---|
| 언어 · 도구 | SystemVerilog · C · VCS / Verdi · Vivado |
| 보드 | Basys-3 |
| 상태 | **보드 동작 확인** — 스위치 입력 → LED 출력 |
| 코드 | [20261216_rv32i_multi](https://github.com/kospher123-sys/verilog_claude/tree/main/20261216_rv32i_multi) · [20261217_rv32i_m_apb](https://github.com/kospher123-sys/verilog_claude/tree/main/20261217_rv32i_m_apb) · [20261222_rv32i_apb](https://github.com/kospher123-sys/verilog_claude/tree/main/20261222_rv32i_apb) |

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
