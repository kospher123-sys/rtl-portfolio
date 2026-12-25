# RTL Design & Verification Portfolio

고근영 | Verilog · SystemVerilog 기반 RTL 설계 및 검증
kospher123@naver.com

AI시스템반도체설계 과정(대한상공회의소 서울기술교육센터, 2026.09~2027.03)에서 수행한
설계·검증 프로젝트를 정리한 저장소입니다.
일자별 실습 이력은 [verilog_claude](https://github.com/kospher123-sys/verilog_claude)에 있습니다.

---

## 프로젝트

### 1. [RV32I CPU 설계 및 명령어 단위 검증](./projects/01-rv32i-cpu)
RISC-V RV32I 정수 명령어 집합 기반 CPU를 단일 사이클로 설계하고, 명령어별 검증
시나리오로 전수 검증한 뒤 5상태 FSM 멀티 사이클 구조로 확장했습니다.
검증 과정에서 ALU 결함 3건과 분기 명령어 결함 1건을 발견해 수정했습니다.

`SystemVerilog` `Vivado / Xsim` `VCS / Verdi` `RISC-V ISA`

<!-- TODO: 파형 캡처 1장 -->

### 2. [SystemVerilog 검증환경 및 UVM 테스트벤치](./projects/02-sv-uvm-verification)
counter, SRAM, FIFO, UART 등 DUT별로 class 기반 테스트벤치(generator · driver ·
monitor · scoreboard)를 설계하고, SRAM DUT를 대상으로 UVM 구조로 확장했습니다.
자체 작성 버전과 표준 구조를 비교해 잘못 이해하고 있던 개념을 정리했습니다.

`SystemVerilog` `UVM` `VCS / Verdi` `Vivado / Xsim`

<!-- TODO: UVM 계층 구조도 또는 파형 캡처 1장 -->

### 3. [센서 데이터 UART·FIFO 전송 시스템](./projects/03-sensor-uart-fifo)
HC-SR04 초음파 센서와 DHT11 온습도 센서의 데이터를 수집해 FIFO 버퍼를 거쳐
UART로 PC에 전송하고, 동시에 FND에 표시하는 시스템을 Basys-3에 구현했습니다.

`Verilog HDL` `Vivado` `Basys-3` `UART / FIFO / FSM`

<!-- TODO: 보드 동작 사진 또는 시리얼 출력 캡처 1장 -->

---

## 기술 스택

| 분류 | 내용 |
|---|---|
| 설계 | Verilog HDL, SystemVerilog, FSM, RISC-V RV32I, AMBA APB, UART, FIFO, SRAM |
| 검증 | class 기반 TB (driver · monitor · scoreboard), UVM, 검증 시나리오 설계 |
| 툴 | Vivado, Xsim, VCS, Verdi, MobaXterm, Git/GitHub |
| 보드 | Basys-3 (Artix-7) |
| 기타 | C, Python, RISC-V Assembly |

---

## 저장소 구조

```
projects/
  01-rv32i-cpu/              설계 의도 · 검증 방법 · 발견한 결함 · 코드
  02-sv-uvm-verification/
  03-sensor-uart-fifo/
docs/                        발표자료 · 검증 보고서
```

각 프로젝트 폴더의 README에 **설계 목표 → 구조 → 검증 방법 → 발견한 결함 → 배운 점**
순서로 정리되어 있습니다.
