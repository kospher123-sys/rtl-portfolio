# RV32I Single-Cycle CPU — 명령어 103개 파형 검증

| | |
|---|---|
| 언어 · 도구 | SystemVerilog · VCS / Verdi · RISC-V GCC |
| 결과 | **103 / 103 PASS** |
| 코드 · 전체 자료 | [verilog_claude / showcase/rv32i_cpu](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/rv32i_cpu) |
| 설계 과정 기록 | [20261203_rv32i](https://github.com/kospher123-sys/verilog_claude/tree/main/20261203_rv32i) — 날짜별 CHANGELOG |
| 검증 보고서 | [**RV32I 명령어 검증 보고서 (PDF, 209장)**](../../docs/rv32i_instruction_verification_report.pdf) |

직접 설계한 RV32I 단일 사이클 CPU 위에서, 명령어 형식별 시나리오 103개를 C·어셈블리로 작성하고
기계어로 바꿔 실행한 뒤 **파형에서 값을 하나씩 대조**한 검증 프로젝트입니다.

Dedicated CPU(제어 FSM + 데이터패스) → RV32I 단일 사이클로 이어진 CPU 설계 작업의 완성작입니다.

---

## 검증 흐름

```
1 시나리오 설계     형식별 일반 케이스 + 엣지 케이스 103개
2 프로그램 작성     R · I 는 C  /  U · B · S · IL · J 는 어셈블리
3 기계어 변환       GCC · 어셈블러 → 32bit 기계어 → .rom
4 메모리 로드       .rom 을 instruction_memory 에 올려 PC = 0 부터 실행
5 VCS 시뮬레이션    단일 사이클 — 한 클럭에 명령어 하나
6 Verdi 파형 확인   register_file · data_memory · PC 를 기댓값과 비교
```

**C와 어셈블리를 나눈 기준이 있습니다.** R·I는 C 변수 연산 한 줄이 명령어 하나로 그대로
컴파일되므로 C로 작성했고, I-type은 연산의 한쪽만 변수로 선언해 나머지가 12bit immediate로
들어가도록 유도했습니다. U·B·S·IL·J는 레지스터·주소·분기 대상을 직접 정해야 하고
`auipc`는 C 컴파일러가 거의 생성하지 않으므로 어셈블리로 작성했습니다.

## 형식별 케이스 수

| R | I | U | B | S | IL | J | 합계 |
|---|---|---|---|---|---|---|---|
| 19 | 22 | 3 | 19 | 7 | 26 | 7 | **103** |

엣지 케이스는 **오버플로**(`0xffffffff + 1`, signed 경계), **부호 확장**(`sra`/`srai`,
`lb` vs `lbu`, 음수 immediate), **시프트 경계**(shamt 31), **비교 경계**(같은 값,
taken/not-taken 양쪽), **바이트 위치**(`sb` +0~+3, `sh` +0/+2)로 나눠 배치했습니다.

## 파형에서 PASS를 판정한 방법

검증에서 가장 손이 많이 간 부분이 **"파형의 어디를 봐야 하는가"** 였습니다.

| | |
|---|---|
| 위치 찾기 | **마커 = 인덱스 + 어셈블리**, 인덱스 = PC / 4. 마커 k 의 시각 = 15 + 10·k ns |
| 판정 시점 | 쓰기는 **다음 상승엣지**에 반영 → 명령어 k 의 결과는 **마커 k+1** 에서 확인 |
| 판정 대상 | `register_file` · `data_memory` · `PC` (hex) |
| 기댓값 | 시나리오 설계 단계에서 미리 계산해 표로 준비 |

B·J는 **실제로 실행된 명령어에만 마커를 두어**, 건너뛴 줄에 마커가 없는 것 자체가
분기가 제대로 걸렸다는 증거가 되도록 했습니다.

### R-type 검증
![R-type 파형](img/wave_rtype.png)

### B-type (분기) 검증
![B-type 파형](img/wave_btype.png)

### 반복문 시나리오
![loop 파형](img/wave_loop.png)

→ **[전체 검증 보고서 (PDF, 209장)](../../docs/rv32i_instruction_verification_report.pdf)** — 형식별 파형 분석 전체
→ 파형 캡처 원본과 마커 목록: [showcase/rv32i_cpu/docs](https://github.com/kospher123-sys/verilog_claude/tree/main/showcase/rv32i_cpu/docs)

## 발견한 결함

**`jalr` 목적지 주소의 최하위 비트 마스킹 누락.** RV32I 명세는 `jalr`의 목적지 계산 결과에서
최하위 비트를 0으로 만들도록(`& ~1`) 정의하고 있는데 이 처리가 빠져 있었습니다.
J-type 시나리오를 파형으로 대조하는 과정에서 발견해 RTL을 수정했습니다.

그 밖의 설계 결함과 수정 이력은 날짜별 CHANGELOG에 **증상 / 원인 / 수정 / 배운 점** 형식으로
기록돼 있습니다 → [20261203_rv32i/versions/CHANGELOG.md](https://github.com/kospher123-sys/verilog_claude/tree/main/20261203_rv32i/versions/CHANGELOG.md)

## 배운 점

- 설계보다 **검증 시나리오를 먼저 정의하는 편이 결함을 빨리 찾습니다.** 엣지 케이스를
  형식별로 나눠 배치했기 때문에, 통합 동작만 봤다면 드러나지 않았을 결함이 걸렸습니다.
- 파형 검증은 "보는 것"이 아니라 **"어디를 볼지 정하는 것"** 이 대부분의 작업이었습니다.
  마커와 판정 시점 규칙을 먼저 세우고 나서야 103개를 일관되게 판정할 수 있었습니다.
- RISC-V Unprivileged ISA 명세를 직접 읽는 것이 강의 자료를 따라가는 것보다 느리지만,
  `jalr` 결함처럼 **명세에만 적혀 있는 제약**은 그렇게 해야 발견됩니다.
