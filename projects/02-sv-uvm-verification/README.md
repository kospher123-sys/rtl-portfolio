# SystemVerilog 검증환경 및 UVM 테스트벤치 구축

DUT별로 class 기반 테스트벤치를 직접 설계하고, 이를 UVM 구조로 확장한 개인 프로젝트입니다.

**기간** 2026.11  ·  **역할** 검증환경 설계 전담 (개인)
**사용 기술** SystemVerilog (class, interface, mailbox, event, 상속·다형성, `$cast`), UVM,
Vivado / Xsim, VCS · Verdi

---

## 1. 설계 목표

재사용 가능한 검증 환경이 왜 그런 구조를 갖는지를, 구성요소를 직접 붙여 보며
확인하는 것이 목표였습니다. 문법을 먼저 외우는 대신 간단한 DUT부터 시작해
구조를 늘려 가는 방식으로 진행했습니다.

## 2. 대상 DUT와 구성

| DUT | 검증 환경 | 비고 |
|---|---|---|
| counter_256 (3-mode) | generator · driver · monitor · scoreboard | 자체 작성본 / 표준 구조본 2종 비교 |
| SRAM (ram_ip_sv) | 동일 구조 + interface | 이후 UVM 확장의 기준 DUT |
| FIFO | 동일 구조 | RTL부터 직접 설계 |
| UART TX / RX | 동일 구조 | RTL부터 직접 설계, 백지 재작성 복습 |

<!-- TODO: 검증환경 구조도 이미지 -->

## 3. 구조를 이해하기 위해 따로 확인한 것

검증 환경의 각 선택이 "왜 그렇게 되어 있는지"를 시뮬레이션으로 확인했습니다.

**monitor에서 입력용·출력용 mailbox를 분리하는 이유**
입력은 start 시점, 출력은 전송 완료 시점으로 관측 시점이 달라 로그가 시간순으로
정렬됩니다. 또 입출력이 1:1로 대응하지 않는 파이프라인·FIFO 구조에서는 단일
mailbox로 통합하는 것 자체가 불가능합니다.

**driver가 start 인가 후 데이터 핀에 `x`를 넣는 이유**
DUT가 start 시점에 데이터를 제대로 래치했는지 검증하기 위한 의도적 장치입니다.
DUT가 핀을 계속 참조하면 `x`가 전송되어 fail이 남습니다.

**event와 mailbox의 동기화 함정**
SystemVerilog의 `event`는 non-persistent라, `->evt`가 `@(evt)`보다 먼저 실행되면
트리거가 사라져 수신 측이 영원히 대기합니다. 또 크기를 지정하지 않은 mailbox는
unbounded로 동작해 `put()`이 블록되지 않으므로, 동기화 제어가 통째로 사라집니다.

## 4. 자체 작성본과 표준 구조본 비교

counter_256 테스트벤치를 **설계 기획만 보고 혼자 작성한 버전**과 **표준 구조를 따른
버전**으로 각각 작성한 뒤, 두 코드를 비교해 잘못 알고 있던 개념과 고칠 코딩 습관을
정리했습니다.

<!-- TODO: 비교 표 또는 CHANGELOG 링크 -->

## 5. UVM 확장

SRAM DUT를 대상으로 다음 계층을 구성했습니다.

```
tb_top
 └ uvm_test_base
    └ env
       └ agent
          ├ sequencer ← sequence (base_seq / base_item)
          ├ driver
          └ monitor
   interface (base_interface)
```

Factory, 매크로, `build_phase` / `connect_phase`의 역할, `uvm_driver #(base_item)`의
파라미터 의미를 항목별로 정리하며 학습했습니다.
FSDB 덤프를 설정하고 Verdi에서 UVM 계층 구조, Sequence View, 메모리 뷰어로
디버깅했습니다.

<!-- TODO: Verdi 화면 캡처 -->

## 6. 배운 점

- 검증 환경의 구조는 "표준이라서"가 아니라 **DUT의 입출력 특성이 요구해서** 그렇게
  되어 있습니다. mailbox 분리가 대표적인 예였습니다.
- 수업 코드를 보지 않고 백지에서 다시 작성해 보면, 이해한 범위와 외운 범위가
  바로 갈립니다.
