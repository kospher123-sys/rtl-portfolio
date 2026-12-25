# SystemVerilog 검증환경 구축 — class TB에서 UVM까지

| | |
|---|---|
| 언어 · 도구 | SystemVerilog · UVM · Vivado / xsim · VCS / Verdi |
| 코드 | [counter_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261106_counter_sv) · [sram_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261109_sram_sv) · [fifo_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261110_fifo_sv) · [uart_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261111_uart_sv) · [uvm](https://github.com/kospher123-sys/verilog_claude/tree/main/20261125_uvm) |

DUT별로 class 기반 테스트벤치를 직접 설계하고 UVM 구조로 확장한 기록입니다.
문법을 먼저 외우는 대신 간단한 DUT부터 시작해 구조를 늘려 가는 방식으로 진행했습니다.

---

## 대상 DUT

| DUT | 작업 | 비고 |
|---|---|---|
| `counter_256` (3 mode) | class TB 2종 작성 | **자작 TB와 수업 코드를 비교**해 차이 6건 정리 |
| SRAM (`ram_ip_sv`) | class TB + interface | UVM 확장의 기준 DUT |
| `fifo_sv` | **RTL부터 직접 설계** + 레퍼런스 모델 검증 | 검사 2542건, 불일치 0건 |
| UART TX / RX | RTL 직접 설계, TB 백지 재작성 복습 | UVM 적용 대상 |

## FIFO — 레퍼런스 모델로 검증

DEPTH 4 FIFO를 처음부터 작성하고, **소프트웨어 큐를 레퍼런스 모델로 두어**
매 사이클 `pop_data`·`full`·`empty`를 대조했습니다.

| 테스트 | 결과 |
|---|---|
| 가득 채우기 · 넘치게 push · 전부 빼기 · 빈 상태 pop | 통과 |
| wrap-around 교대, 동시 push + pop (빈 / 중간 / 가득), 랜덤 1000회 | 통과 |
| **합계** | **검사 2542건, 불일치 0건** |

통과했지만 설계 리뷰에서 **문제점 6건**을 따로 정리했습니다 — 파라미터가 외부로 노출되는 구조,
읽기 타이밍 계약이 모호한 점 등. `full`(상태)을 `ready`(허가)로 바꾸는 v2 재설계 계획까지
CHANGELOG에 기록했습니다.

→ [20261110_fifo_sv/versions/CHANGELOG.md](https://github.com/kospher123-sys/verilog_claude/tree/main/20261110_fifo_sv/versions/CHANGELOG.md)

## counter_256 — 자작 TB와 수업 코드 비교

같은 DUT에 **TB를 두 번 작성**했습니다. 설계 기획만 보고 혼자 짠 버전(`v1_problem`)과
수업 코드를 따라 짠 버전(`v2_fixed`)을 비교해, 잘못 이해하고 있던 개념과 고칠 코딩 습관
6건을 정리했습니다. 버그 수정 이력이 아니라 **두 접근의 차이를 분석한 기록**입니다.

→ [20261106_counter_sv/versions/CHANGELOG.md](https://github.com/kospher123-sys/verilog_claude/tree/main/20261106_counter_sv/versions/CHANGELOG.md)

## UVM — UART RX 검증

직접 만든 class TB 구조를 UVM의 정해진 계층으로 옮기는 단계입니다.

```
uvm_test_uart
 └ uart_rx_environment
    ├ uart_rx_agent_in   → uart_rx_sequence → uart_rx_driver
    └ uart_rx_agent_out  → uart_rx_monitor_in · uart_rx_monitor_out
                           → scoreboard
```

- `uart_rx_pkg`에 baud 파라미터와 `kind_e` enum(`FASTER` · `NORMAL` · `SLOWER`)을 두고,
  **보드레이트를 ±5% 틀어 수신기가 타이밍 오차를 견디는지** 보는 시나리오를 구성했습니다.
- ```uvm_analysis_imp_decl(_in)``` / `(_out)` 매크로로 scoreboard가 입력과 출력을
  **서로 다른 포트로** 받게 했습니다. 입출력 시점이 다르기 때문에 필요합니다.

## 검증환경 구조를 이해하기 위해 따로 확인한 것

**monitor에서 입력용·출력용 mailbox를 분리하는 이유.** 입력은 start 시점, 출력은 전송 완료
시점으로 관측 시점이 달라 로그가 시간순으로 정렬됩니다. 또 입출력이 1:1로 대응하지 않는
파이프라인·FIFO 구조에서는 단일 mailbox로 통합하는 것 자체가 불가능합니다.
UVM의 `analysis_imp_decl`이 같은 문제를 표준 방식으로 푼 것입니다.

**driver가 start 인가 후 데이터 핀에 `x`를 넣는 이유.** DUT가 start 시점에 데이터를
제대로 래치했는지 검증하기 위한 의도적 장치입니다. DUT가 핀을 계속 참조하면 `x`가
전송되어 fail이 남습니다.

**event와 mailbox의 동기화 함정.** SystemVerilog의 `event`는 non-persistent라
`->evt`가 `@(evt)`보다 먼저 실행되면 트리거가 사라져 수신 측이 영원히 대기합니다.
또 크기를 지정하지 않은 mailbox는 unbounded로 동작해 `put()`이 블록되지 않으므로
동기화 제어가 통째로 사라집니다.

## 배운 점

- 검증 환경의 구조는 "표준이라서"가 아니라 **DUT의 입출력 특성이 요구해서** 그렇게
  되어 있습니다. mailbox 분리와 `analysis_imp_decl`이 같은 문제의 두 가지 답입니다.
- **통과한 설계에도 리뷰할 거리가 남습니다.** FIFO는 2542건 전부 통과했지만, 인터페이스
  계약 관점에서 보면 고칠 것이 6건 있었습니다.
- 수업 코드를 보지 않고 백지에서 다시 작성해 보면 이해한 범위와 외운 범위가 바로 갈립니다.
