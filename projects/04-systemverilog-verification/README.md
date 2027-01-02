# SystemVerilog 검증환경 구축 — class TB에서 UVM까지

| | |
|---|---|
| 언어 · 도구 | SystemVerilog · UVM · Vivado / xsim · VCS / Verdi |
| 코드 | [counter_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261106_counter_sv) · [sram_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261109_sram_sv) · [fifo_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261110_fifo_sv) · [uart_sv](https://github.com/kospher123-sys/verilog_claude/tree/main/20261111_uart_sv) · [uvm](https://github.com/kospher123-sys/verilog_claude/tree/main/20261125_uvm) · [fnd UVM](https://github.com/kospher123-sys/verilog_claude/tree/main/20261223_rv32i_apb_soc/tb) |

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
| `fnd_controller` | **직접 설계한 APB Completer 를 UVM 으로 검증** | 테스트 T0~T9, 검사 13,029건 불일치 0건 |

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

## FND Controller — 설계한 블록을 직접 검증

[APB SoC 팀 프로젝트](../02-rv32i-apb-soc)에서 담당해 설계한 `fnd_controller` 를
대상으로 UVM 환경을 구성했습니다. **설계와 검증을 같은 블록으로 한 바퀴 돈 사례**입니다.

```
fnd_uvm_pkg
├── fnd_if · fnd_item          APB 인터페이스 · 트랜잭션
├── fnd_ref_model              레퍼런스 모델
├── fnd_driver · fnd_monitor   SETUP/ACCESS 구동 · 버스와 7-seg 출력 관측
├── fnd_scoreboard · fnd_env
├── fnd_seq_lib                시퀀스
└── fnd_test_lib               테스트 T0~T9 + test_regression
```

| 그룹 | 테스트 | 보는 것 |
|---|---|---|
| t0 | `reset` · `reset_wr` · `async_reset` | 리셋값, 쓰기 도중 리셋, 비동기 리셋 |
| t1 | `basic` · `bank_cross` · `lane` · `walking` · `unused_bits` · `reset_rewrite` · `proto_viol` | 레지스터 접근, 뱅크 경계, 바이트 레인, 워킹 1, 미사용 비트, 프로토콜 위반 |
| t2 · t3 | `protocol` · `addr` | APB 규약, 주소 디코드 |
| t4 | `set_switch` · `tearing` | 표시 세트 전환과 전환 중 찢김 |
| t5 ~ t8 | `font` · `dp` · `onoff` · `timebase` | 폰트 변환, DP, 전체 소등, 스캔 타이밍 |

### 회귀 결과

```
===== SCOREBOARD SUMMARY =====
writes      : 396
read  OK    : 331     ERR : 0
output OK   : 12698   ERR : 0

UVM_FATAL : 0    UVM_ERROR : 0    UVM_WARNING : 0
```

t0 ~ t9 를 `test_regression` 으로 한 번에 돌려 **출력 검사 12,698건 · 되읽기 331건,
불일치 0건**을 확인했습니다. 시뮬레이션 시간 135.2 µs.

`T9` 는 **제약 랜덤**입니다. T0~T8 이 직접 짠 시나리오라면 T9 는 제약 안에서 무작위로
자극을 만들어 127.4 ~ 135.2 µs 구간을 채웁니다 — 생각하지 못한 조합을 찾는 쪽입니다.

![set 전환 중 찢김 관측](img/fnd_tearing.png)

**`tearing` 이 이 DUT 고유의 테스트입니다.** FND 는 버스 쓰기가 멈춰도 출력이 계속
돌아가므로, 표시 세트를 바꾸는 순간 **이전 세트와 다음 세트가 한 화면에 섞인 프레임**이
나올 수 있습니다. 값을 핀에 그대로 꽂는 GPO 에는 존재하지 않는 고장 모드라,
**DUT 의 성격이 테스트 목록을 정한다**는 것을 다시 확인한 지점이었습니다.

회귀를 돌릴 수 있게 하려고 **설계 쪽에 파라미터를 넣었습니다** —
`DIV` 125,000 → 10, `SCANS` 200 → 4. 실제 스캔 주기였다면 같은 회귀가
**1만 배 이상** 걸려 돌릴 수 없습니다.

`T4-4` 는 스캔 중간에 세트를 바꾸되 `ds_sel` 0~3 **네 지점 각각에서** 전환해
찢김이 나는 자리를 전부 훑습니다. `T5` 는 ASCII `0x00~0xFF` 를 전수 확인합니다.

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
- **회귀가 돌아가게 만드는 것도 설계의 일부입니다.** FND 는 스캔 주기를 그대로 두면
  테스트 하나도 끝나지 않습니다. 검증이 쓸 수 있도록 파라미터를 열어 두는 판단을
  설계 단계에서 해야 했습니다.
