# RTL 설계 · 검증 포트폴리오

**고근영** · Verilog / SystemVerilog 기반 RTL 설계 및 검증
한국해양대학교 전기전자공학전공 (2025.08 졸업)
AI시스템반도체설계 과정 수료 예정 — 대한상공회의소 서울기술교육센터 (2026.09 ~ 2027.03)
kospher123@naver.com

> 이 저장소는 **완성 프로젝트의 요약**입니다.
> 날짜별 실습 이력과 전체 코드는 [**verilog_claude**](https://github.com/kospher123-sys/verilog_claude)에 있습니다 — 실습 폴더 35개, 제출 과제 18건.

---

## 프로젝트

### 1. [RV32I Single-Cycle CPU — 명령어 103개 파형 검증](./projects/01-rv32i-cpu-verification)

직접 설계한 RV32I CPU 위에서 명령어 형식별 시나리오 **103개**를 C·어셈블리로 작성하고,
기계어로 변환해 VCS로 실행한 뒤 Verdi 파형에서 레지스터·메모리·PC 값을 하나씩 대조했습니다.
**103 / 103 PASS**, 검증 중 `jalr` 목적지 주소의 `& ~1` 마스킹 누락을 발견해 RTL을 수정했습니다.

`SystemVerilog` `VCS / Verdi` `RISC-V GCC`

→ [**검증 보고서 PDF (209장)**](./docs/rv32i_instruction_verification_report.pdf)

### 2. [RV32I + AMBA APB — 멀티 사이클 확장과 SoC 구성](./projects/02-rv32i-apb-soc)

단일 사이클 CPU를 5상태 FSM 멀티 사이클로 재설계하고, CPU와 메모리 사이에 **APB 버스**를 넣어
주소로 주변장치를 선택하는 구조로 바꿨습니다. GPO·GPI Completer를 붙여 Basys-3에서
**C 프로그램이 버스를 거쳐 스위치를 읽고 LED를 제어**하는 것까지 확인했습니다.
이어진 4인 팀 프로젝트에서 Completer를 6종으로 확장했고, **FND Controller 설계·검증**을 담당했습니다.
구현 단계의 **setup 슬랙 위반(WNS −0.005 ns)** 은 명령어 레지스터를 추가해 **+0.121 ns, 위반 0건**으로 해결했습니다.

`SystemVerilog` `AMBA APB` `C` `Vivado` `Basys-3`

### 3. [센서 · UART 통합 시스템](./projects/03-sensor-uart-system)

스톱워치/시계 + 초음파(HC-SR04) + 온습도(DHT11) + UART 양방향 통신을 **하나의 top module로 통합**했습니다.
버튼으로도 UART 명령으로도 같은 기능을 제어합니다. RTL 24개 파일, top 아래 19개 블록.

`Verilog` `Vivado / xsim` `Basys-3`

### 4. [SystemVerilog 검증환경 구축](./projects/04-systemverilog-verification)

DUT별로 class 기반 테스트벤치(generator · driver · monitor · scoreboard)를 설계하고 UVM으로 확장했습니다.
직접 설계한 FIFO는 소프트웨어 큐를 레퍼런스 모델로 두고 대조해 **검사 2542건, 불일치 0건**을 확인했습니다.
APB `fnd_controller`는 **직접 설계한 블록을 UVM으로 검증**해 지시 테스트 T0~T9 와 제약 랜덤, 회귀를 구성했습니다.

`SystemVerilog` `UVM` `Vivado / xsim`

---

## 기술 스택

| 분류 | 내용 |
|---|---|
| 설계 | Verilog HDL, SystemVerilog, FSM, RISC-V RV32I (단일 · 멀티 사이클), AMBA APB, UART, FIFO, SRAM |
| 검증 | class 기반 TB (generator · driver · monitor · scoreboard), UVM, 레퍼런스 모델 대조, 명령어 단위 시나리오 설계 |
| 툴 | Vivado · xsim, VCS · Verdi, MobaXterm, RISC-V GCC, Git |
| 보드 | Basys-3 (xc7a35tcpg236-1) |
| 기타 | C, Python, RISC-V Assembly |

---

## 작업 방식

코드를 고칠 때마다 `versions/`에 사본을 남기고 **증상 / 원인 / 수정 / 배운 점** 네 항목으로
CHANGELOG에 기록합니다. 챕터가 끝나면 가치 있는 항목을 폴더 README의 "배운 점"으로 승격하고,
완성 프로젝트를 스냅샷으로 복제합니다.

→ [운영 수칙](https://github.com/kospher123-sys/verilog_claude/tree/main/docs/operations.md) · [구조 결정 기록](https://github.com/kospher123-sys/verilog_claude/tree/main/docs/decisions.md)
