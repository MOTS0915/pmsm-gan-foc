# 01. STM32CubeMX 보드 설정 정리 (NUCLEO-G474RE)

작성: 2026-12-05

1단계 펌웨어 시작 전, 보드 동작 확인용 프로젝트(`g474_bringup`)를 만들며 정리한 CubeMX 설정과 개념

- 대상 보드: NUCLEO-G474RE (STM32G474RET6, Cortex-M4 170 MHz)
- 목표: LED 깜빡이기 + PC로 시리얼 출력 (IHM07M1, 모터는 아직 연결 안 함)

## 목차

1. 개발 환경
2. 보드 하드웨어 요약
3. 프로젝트 생성 순서
4. Board Selector와 MCU Selector
5. BSP(HMI) 기능
6. Pinout & Configuration
7. Clock Configuration
8. Project Manager
9. 재생성 워크플로와 Git
10. 디버깅 기초
11. RTOS를 쓸 때 Timebase
12. 모터 제어 단계에서 쓸 주변장치
13. 생성 전 체크리스트
14. 참고 자료

---

## 1. 개발 환경

### 1-1. 도구 구성

| 도구 | 역할 |
|---|---|
| STM32CubeMX | 핀·클럭·주변장치 설정(.ioc), 초기화 코드 생성 |
| STM32CubeIDE (Eclipse 기반) | 편집·빌드·디버그 |
| STM32CubeIDE for VS Code | 같은 역할을 VS Code 위에서 수행하는 ST 공식 확장 묶음 |

- STM32CubeIDE 2.0.0(2025년 11월)부터 CubeMX가 IDE에서 분리됨
- CubeIDE 2.x의 새 프로젝트 마법사는 보드를 골라도 시작 코드와 링커 파일만 있는 빈 프로젝트 생성 (.ioc 없음, LED·UART·클럭 설정 없음)
- 따라서 흐름은 **CubeMX에서 생성 → IDE로 가져오기 → 빌드·디버그**
- CubeIDE 마법사를 쓸 경우: Targeted Language = C, Targeted Binary Type = Executable (Static Library는 다른 프로젝트에 넣을 라이브러리용)

### 1-2. Eclipse 버전과 VS Code 버전

| | Eclipse 기반 CubeIDE | CubeIDE for VS Code |
|---|---|---|
| 장점 | 자료·튜토리얼이 많음, 디버그 기능 성숙 | 익숙한 VS Code, Git·Copilot 연동, CMake·Ninja 표준 빌드 |
| 단점 | 무겁고 화면이 복잡함 | 비교적 새로워 자료가 적음, 일부 고급 디버그 기능은 추가 중 |
| 디버그 | ST-LINK, J-Link | ST-LINK, J-Link, 라이브 데이터, SFR, 오류 분석 등 |

- CubeMX에서 CMake 프로젝트로 생성하면 두 IDE 모두에서 열 수 있음
- 이번 bring-up은 Eclipse 기반 CubeIDE 사용

### 1-3. 경로 규칙

- 프로젝트 경로에 **한글·띄어쓰기 금지** (예: `C:\dev\stm32\`)
- "바탕 화면"처럼 한글이 들어간 경로는 빌드·디버그 도구에서 오류 원인이 될 수 있음

---

## 2. 보드 하드웨어 요약

### 2-1. 구성

```
PC ─(USB)─ ST-LINK V3E (보드 위쪽, 내장 디버거) ─(SWD 2선)─ STM32G474 (보드 아래쪽)
                         └─ 가상 COM 포트 ─(LPUART1)─┘
```

- USB 케이블 하나로 전원, 디버그, PC 시리얼 통신이 모두 해결됨
- 별도 디버거 불필요 (3단계 자작 보드에서는 별도 디버거 필요)

### 2-2. 주요 핀

| 핀 | 연결 | 비고 |
|---|---|---|
| PA5 | LD2 (초록 사용자 LED) | GPIO 출력 |
| PC13 | B1 (파란 사용자 버튼) | GPIO 입력, 보드에 외부 저항 있음 |
| PA2 / PA3 | LPUART1 TX / RX → ST-LINK 가상 COM | PC 통신 |
| PA13 / PA14 | SWDIO / SWCLK → ST-LINK | 디버그 |
| PB3 | SWO → ST-LINK | 트레이스 출력 (선택) |
| PF0 / PF1 | HSE 24 MHz 크리스털 (X3) | 6 pF, 20 ppm |
| PC14 / PC15 | LSE 32.768 kHz 크리스털 (X2) | RTC용 |

### 2-3. 다른 용도로 쓰면 안 되는 핀

- PA13, PA14 (디버그), PA2, PA3 (PC 통신), PF0, PF1 (24 MHz 크리스털), PC14, PC15 (32 kHz 크리스털)
- IHM07M1 핀 배치를 정할 때 이 핀들과 겹치지 않는지 확인 필요

---

## 3. 프로젝트 생성 순서

1. 보드만 USB로 연결 (IHM07M1, 모터, 12 V 전원은 연결하지 않음)
2. CubeMX → **Board Selector** → `NUCLEO-G474RE` 검색 → Start Project
3. 초기화 창
   - 주변장치를 기본 모드로 초기화: **Yes**
   - BSP(HMI) 항목 LED, Button, Virtual COM Port: **모두 해제**
   - Generate demonstration code: **해제**
4. Pinout & Configuration 설정 (6장)
5. Clock Configuration에서 HCLK 170 MHz (7장)
6. Project Manager 설정 (8장)
7. GENERATE CODE (처음이면 STM32Cube FW_G4 패키지 다운로드)
8. 생성 폴더 확인: `g474_bringup.ioc`, `Core/`, `Drivers/`, `.project`, `.cproject`
9. CubeIDE → File → Import → General → Existing Projects into Workspace → 폴더 선택

---

## 4. Board Selector와 MCU Selector

| | MCU/MPU Selector | Board Selector |
|---|---|---|
| 고르는 것 | 칩 자체 (예: STM32G474RET6) | ST 개발 보드 (예: NUCLEO-G474RE) |
| 처음 화면 | 모든 핀이 비어 있음 | 보드 배선대로 핀 이름이 붙어 있음 |
| 자동 설정 | 없음 (클럭도 HSI 기본) | LED, 버튼, VCP, SWD, 크리스털 등 |
| 쓰는 경우 | 자작 보드 | ST 평가 보드 |

- 생성되는 HAL 코드 구조는 같고 시작 설정만 다름
- 1단계(Nucleo): Board Selector
- 3단계(자작 GaN 보드): MCU Selector, 1단계 .ioc를 참고해 PWM·ADC 핀 배치 이전
- 그 밖에 Example Selector(ST 예제에서 시작), Cross Selector(호환 칩 찾기)도 있음

---

## 5. BSP(HMI) 기능

### 5-1. 무엇인가

- BSP(Board Support Package): ST가 개발 보드 부품을 쉽게 쓰라고 만든 드라이버 묶음
- HMI(Human Machine Interface): 사람이 보고 누르고 읽는 부품 (LED, 버튼, 가상 COM 포트)
- 체크하면 `stm32g4xx_nucleo.c/.h`가 추가되고 해당 주변장치를 BSP가 관리

| 하고 싶은 일 | BSP 사용 | HAL 직접 사용 |
|---|---|---|
| LED 토글 | `BSP_LED_Toggle(LED_GREEN);` | `HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);` |
| 버튼 읽기 | `BSP_PB_GetState(BUTTON_USER);` | `HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);` |
| PC 전송 | `BSP_COM_Init(COM1, ...)` | `HAL_UART_Transmit(&hlpuart1, ...);` |

### 5-2. 장단점

- 장점: 핀 번호 없이 이름으로 사용, 다른 Nucleo 보드로 이식 쉬움, ST 예제와 호환
- 단점: 주변장치 설정이 잠김, 동작이 한 단계 가려짐, 자작 보드에는 없음
- 모터 제어 프로젝트는 DMA·인터럽트를 직접 다뤄야 하므로 **BSP 끄고 HAL 직접 사용**
- Generate demonstration code: BSP 함수로 LED·버튼·COM 예제를 넣는 옵션, BSP를 끄면 같이 끔

### 5-3. 증상과 해결

- 증상: LPUART1이 회색, 툴팁 "IP under HMI BSP driver control"
- 원인: 가상 COM 포트를 BSP가 관리 중
- 해결
  1. 왼쪽 목록의 BSP 항목에서 Virtual COM Port, LED, Button 해제
  2. Connectivity → LPUART1 → Mode = Asynchronous, 115200 8N1
  3. 핀이 **PA2(TX), PA3(RX)**인지 확인 (그냥 켜면 PC0/PC1에 잡히는 경우 있음)
  4. PA5 = GPIO_Output, 라벨 `LD2`, PC13 = GPIO_Input, 라벨 `B1`
- 또는 새 프로젝트를 만들며 초기화 창에서 BSP 항목을 처음부터 해제

---

## 6. Pinout & Configuration

### 6-1. 핀 색과 표시

| 표시 | 의미 |
|---|---|
| 초록 | 설정 완료 |
| 노랑·주황 | 일부만 설정 또는 경고 (기능 이름은 있는데 해당 모드가 꺼짐 등) |
| 회색 | 다른 기능(BSP 등)이 사용 중이거나 사용 불가 |
| 빨강 | 충돌, 생성 전 반드시 해결 |
| 압정 아이콘 | 핀 고정(pinned), 자동 재배치에서 제외 |

- 예: PB3 노랑 `[T_SWO] SYS_JTDO-SWO (no mode)`
  - 보드 라벨(T_SWO)과 기능(SWO)은 지정됐지만 SYS Debug가 Serial Wire라 SWO 미사용
  - 그대로 두면 코드에 영향 없음
  - SWO를 쓰려면 Debug = Trace Asynchronous Sw, 핀을 비우려면 PB3 → Reset_State
- 핀 우클릭 → Enter User Label로 이름 지정 → 코드에 `이름_Pin`, `이름_GPIO_Port` 생성

### 6-2. SYS

**Debug**

| 선택지 | 의미 | 사용 핀 |
|---|---|---|
| Disable | 디버그 핀을 GPIO로 해제 | 없음 |
| **Serial Wire** | 2선 SWD, ST-LINK 방식 | PA13, PA14 |
| Trace Asynchronous Sw | SWD + SWO (디버거로 printf·실행 정보 출력, SWV) | PA13, PA14, PB3 |
| JTAG (4/5 pins) | 예전 표준, 핀 더 사용 | PA13, PA14, PA15, PB3 (+PB4) |

- **Serial Wire 고정**, Disable 후 핀을 다른 용도로 쓰면 실행 중 디버거 연결 불가

**System Wake-Up 1~5**

- Standby·Shutdown 같은 깊은 절전 모드에서 칩을 깨우는 전용 핀 (번호별로 핀이 정해져 있음)
- 대략 WKUP1 = PA0, WKUP2 = PC13, WKUP3 = PE6, WKUP4 = PA2, WKUP5 = PC5 (체크하면 칩 그림에서 확인 가능)
- 모터 제어기는 절전 모드를 쓰지 않으므로 **모두 해제** (WKUP4는 LPUART TX와 같은 핀)

**Timebase Source**

- `HAL_Delay()`와 HAL 타임아웃용 1 ms 기준 시계
- **SysTick** 유지 (RTOS를 쓰면 TIM6 등으로 변경, 11장)

**기타 (보이면)**

- Dead Battery Signals disabled: USB-C 전원 협상(UCPD)용 리셋 직후 풀다운(PB4, PB6)을 끄는 옵션, 해당 핀을 다른 용도로 쓸 가능성이 있으므로 체크 권장
- Power Voltage Detector In: 전원 전압 감시 외부 입력, 미사용

### 6-3. RCC

| 항목 | 설정 | 이유 |
|---|---|---|
| High Speed Clock (HSE) | **Crystal/Ceramic Resonator** | 보드의 24 MHz 크리스털 사용 (PF0, PF1) |
| Low Speed Clock (LSE) | Disable | RTC 미사용 |
| CSS (Clock Security System) | 지금은 끔, 모터 단계에서 켜기 권장 | HSE 정지 시 HSI로 자동 전환 + 인터럽트 |
| MCO | 끔 | 내부 클럭을 핀으로 출력 (클럭 측정용) |

- HSE 발진 실패 시 클럭 설정 함수가 실패해 `Error_Handler()` 무한 루프에 빠짐 (시작하자마자 멈춘 것처럼 보임)
- 확인: 디버거로 Pause → `Error_Handler`에서 멈췄는지 확인, 보드 기본 상태는 SB25·SB26 ON, SB24·SB27·SB28 OFF
- 문제가 계속되면 일단 HSI로 바꿔 진행

### 6-4. GPIO

**핀 역할**

| 선택지 | 의미 | 예 |
|---|---|---|
| GPIO_Output | 출력 | LED, 드라이버 Enable, 디버그 핀 |
| GPIO_Input | 입력 | 버튼, Fault 신호 |
| GPIO_EXTIx | 입력 + 변화 시 인터럽트 | 버튼 즉시 반응 |
| GPIO_Analog | 디지털 기능 끔 | 미사용 핀, ADC 입력 |
| Reset_State | 설정 안 함 | |

**세부 설정 (System Core → GPIO)**

| 항목 | 선택지 | 의미 |
|---|---|---|
| GPIO output level | Low / High | 초기화 직후 출력값 |
| GPIO mode | Push Pull / Open Drain | 출력 회로 방식 |
| Pull-up/Pull-down | No pull / Pull-up / Pull-down | 내부 저항으로 기본값 고정 |
| Maximum output speed | Low ~ Very High | 에지 기울기 (빠를수록 EMI·링잉 증가) |
| User Label | 이름 | 코드에서 쓸 이름 |

- Push Pull: High는 3.3 V로 밀고 Low는 GND로 당김 (일반 신호)
- Open Drain: Low만 당기고 High는 놓음, 외부 풀업 필요 (I2C, 다른 전압으로 올릴 때)
- 출력 속도는 주파수 상한이 아니라 에지 가파름, LED는 Low로 충분

**풀업·풀다운 세 가지**

| 선택지 | 연결 | 신호 없을 때 값 |
|---|---|---|
| No pull-up and no pull-down | 저항 없음 | 외부 회로에 따름 |
| Pull-up | 핀 ─ 약 40 kΩ ─ 3.3 V | 1 |
| Pull-down | 핀 ─ 약 40 kΩ ─ GND | 0 |

| 상황 | 선택 |
|---|---|
| 버튼이 핀과 GND 사이 | Pull-up (평소 1, 누르면 0, Active Low) |
| 버튼이 핀과 3.3 V 사이 | Pull-down (평소 0, 누르면 1) |
| 상대 출력이 오픈 드레인 (드라이버 Fault 등) | Pull-up |
| 보드에 외부 저항 있음 | No pull |
| 출력 핀 | No pull |

- 떠 있는 입력(floating)은 노이즈로 0과 1이 마구 바뀜 → 기본값 고정 필요
- 내부 저항은 약해서 긴 선·노이즈 환경에서는 외부 저항(4.7~10 kΩ) 사용
- **펌웨어가 GPIO를 초기화하기 전(리셋 중)에는 내부 풀 저항이 없음** → 안전 신호는 반드시 보드에 외부 저항
  - 예: 3단계 GaN 보드의 게이트 드라이버 Enable은 외부 풀다운으로 기본 꺼짐
- **초기 출력값**: IHM07M1 Enable 핀 등 드라이버 활성화 신호는 반드시 Low로 시작

**이번 설정**

| 핀 | 라벨 | 모드 | 초기값 | 풀 | 속도 |
|---|---|---|---|---|---|
| PA5 | LD2 | GPIO_Output, Push Pull | Low | No pull | Low |
| PC13 | B1 | GPIO_Input | - | No pull | - |

**코드**

```c
HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_SET);    /* High */
HAL_GPIO_WritePin(LD2_GPIO_Port, LD2_Pin, GPIO_PIN_RESET);  /* Low */
HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);                 /* 반전 */
GPIO_PinState s = HAL_GPIO_ReadPin(B1_GPIO_Port, B1_Pin);    /* 읽기 */
```

- 버튼 극성(눌렀을 때 0인지 1인지)은 Live Expressions로 직접 확인

**버튼 인터럽트 (선택)**

1. PC13 → GPIO_EXTI13, 모드 External Interrupt (Rising 또는 Falling)
2. NVIC → EXTI line[15:10] interrupts 체크
3. 콜백 작성

```c
/* USER CODE BEGIN 4 */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  if (GPIO_Pin == B1_Pin) {
    HAL_GPIO_TogglePin(LD2_GPIO_Port, LD2_Pin);
  }
}
/* USER CODE END 4 */
```

**알아 둘 것**

- 디버그용 GPIO 하나 확보: FOC 인터럽트 시작 High, 끝 Low → 계산 시간·주기 측정
- 인터럽트 안의 빠른 토글은 레지스터 직접 사용
  - `GPIOA->BSRR = GPIO_PIN_5;` (High)
  - `GPIOA->BSRR = (uint32_t)GPIO_PIN_5 << 16;` (Low)
- Code Generator의 "Set all free pins as analog": 미사용 핀을 아날로그로 두어 노이즈·전력 감소

### 6-5. LPUART1 (PC 통신)

**설정**: Mode = Asynchronous, 115200 bps, 8 Bits, Parity None, Stop 1, 핀 PA2/PA3, Hardware Flow Control = Disable

**용도**

1. 상태 메시지 (초기화 완료, 엔코더 오프셋, 과전류 등)
2. 데이터 기록 (i_d, i_q, 속도, 각도 → PC에서 그래프, 오실로스코프 대체, 튜닝·파라미터 측정·실험 데이터)
3. 명령 수신 (속도 지령, 게인 변경, 정지)

**연결**

- 지금(Nucleo): 추가 배선 없음, ST-LINK가 USB 가상 COM으로 변환
  - Windows 장치 관리자 → 포트 → "STMicroelectronics STLink Virtual COM Port (COMx)"
  - 시리얼 터미널(Tera Term, PuTTY, VS Code Serial Monitor)로 115200 bps 연결
- 다음 단계: Python(pyserial)으로 수신 → CSV 저장 → 그래프
- 3단계 자작 보드: USB-UART 변환기(3.3 V, TX↔RX 엇갈림 연결), G4 내장 USB, 또는 FDCAN
  - 보드 설계 시 SWD 커넥터 옆에 UART(TX, RX, GND) 핀도 빼 둘 것

**통신 속도는 무조건 높을수록 좋은가 → 아님**

- 속도 오차: 클럭 분주로 만들므로 높은 속도일수록 오차 맞추기 어려움, 양쪽 차이가 대략 2~3% 넘으면 깨짐, 표준 값(115200, 921600) 권장
- 노이즈: 비트 시간이 짧을수록 PWM 스위칭 노이즈에 취약, 빠를 때는 체크섬 필수
- CPU 부담: 블로킹 전송·바이트 인터럽트는 부담 증가 → 빠르면 DMA
- PC 쪽 처리 한계: USB 지연, OS 버퍼, Python 처리로 데이터 누락 가능

**필요 대역폭 계산**

- UART 1바이트 = 10비트 (시작 1 + 데이터 8 + 정지 1)
- 115200 bps ≈ 초당 11.5 kB
- 20 kHz마다 변수 4개 × 2바이트 = 초당 160 kB ≈ 1.6 Mbps 필요
- 10번에 1번만 보내면 약 160 kbps

| 용도 | 방법 |
|---|---|
| 상태 메시지, 명령 | 115200 bps 문자열 |
| 느린 변수 (속도, 온도) | 115200~921600 bps, 수 ms마다 |
| 빠른 파형 (전류 루프 튜닝) | **RAM에 캡처 후 천천히 전송** (과전류 블랙박스 링 버퍼와 같은 구조) |

**8N1**

- 8 = 데이터 8비트, N = 패리티 없음, 1 = 정지 비트 1개
- 프레임: 쉼(1) → 시작 비트(0) → 데이터 d0~d7 (LSB부터) → (패리티) → 정지 비트(1)
- 예: 'A'(0x41) → `0 | 1 0 0 0 0 0 1 0 | 1`
- 클럭 선 없이 양쪽이 같은 속도를 약속하고, 시작 비트 하강 에지 기준으로 각 비트 중앙에서 읽음

| 표기 | 의미 | 사용처 |
|---|---|---|
| 8N1 | 패리티 없음 | PC 통신 기본 |
| 8E1 / 8O1 | 짝수 / 홀수 패리티 | Modbus 등 산업용 |
| 8N2 | 정지 비트 2개 | 느린 장치 |

- 패리티는 1비트 오류만 검출 → 데이터 기록은 패킷 단위 체크섬(CRC) 권장
- **CubeMX Word Length는 패리티 포함 길이**: 8E1은 Word Length 9 Bits + Parity Even (8 Bits로 두면 데이터가 7비트로 줄어듦)

**엔디안**

- 바이트 안의 비트 순서: UART 규격으로 LSB 먼저 (하드웨어가 처리, 신경 쓸 필요 없음)
- 여러 바이트 값의 바이트 순서: UART는 넘겨준 순서대로 보낼 뿐 → **내가 정하는 약속**
  - 1000 = 0x03E8 → 리틀 엔디안 `E8 03`, 빅 엔디안 `03 E8`
- STM32(Cortex-M4)와 PC(x86, Apple 실리콘) 모두 리틀 엔디안 → **STM32↔PC는 리틀 엔디안으로 통일**
- TCP/IP(네트워크 바이트 순서), Modbus 등은 빅 엔디안 → 해당 장치와 통신할 때는 그 규격을 따름

```c
int16_t iq_mA = 1000;
uint8_t buf[2];
buf[0] = (uint8_t)(iq_mA & 0xFF);        /* 낮은 바이트 먼저 */
buf[1] = (uint8_t)((iq_mA >> 8) & 0xFF);
```

```python
import struct
iq_mA, = struct.unpack('<h', data)   # '<' 리틀 엔디안, 'h' int16
```

- 구조체 통째 memcpy는 패딩 때문에 위치가 어긋날 수 있음 → 필드별 직렬화 또는 `__attribute__((packed))`
- 패킷 형식(헤더, 필드 크기, 엔디안, 순번, 체크섬)을 문서로 정해 두기

**하드웨어 플로우 제어**

- RTS(내가 받을 수 있음)·CTS(상대가 받을 수 있을 때만 송신) 선을 추가해 수신 버퍼 넘침 방지
- 소프트웨어 방식(XON/XOFF 문자)은 이진 데이터에 부적합
- RS485 (Driver Enable)는 별개 기능 (RS-485 송수신 전환 핀 제어)
- Nucleo 가상 COM은 TX, RX만 연결 → **Disable**, 손실 감지는 순번 + 체크섬으로

### 6-6. VREFBUF와 VREFINT

- VREFBUF: ADC·DAC 기준 전압(2.048 / 2.5 / 2.9 V)을 칩 내부에서 만들어 VREF+ 핀으로 출력
  - ADC 값 = (입력 전압 ÷ VREF+) × 4095 → VREF+가 측정의 눈금
- Nucleo는 기본적으로 VREF+가 VDDA(3.3 V)에 연결된 것으로 보임 → 켜면 출력이 부딪힘 → **Disable**
- 모터 전류 측정은 VDDA 기준이 오히려 유리: IHM07M1 증폭기 오프셋(약 1.65 V)도 같은 3.3 V 기준이라 전원 변동이 상쇄 (비율 측정, ratiometric)
- VREFINT: 내부 약 1.2 V 기준을 ADC 채널로 읽어 실제 VDDA를 계산하는 기능 (핀 출력 없음), ADC 정확도 점검에 사용

---

## 7. Clock Configuration

흐름: 왼쪽 클럭 원천 → 가운데 PLL·선택기 → 오른쪽 버스·주변장치

### 7-1. 클럭 원천

| 이름 | 무엇 | 정확도 | 용도 |
|---|---|---|---|
| HSI 16 MHz | 내부 RC | ±1% | 기본값, 외부 부품 불필요 |
| HSE 4~48 MHz | 외부 크리스털 (보드 24 MHz) | 20 ppm | 정밀 시간 기준 |
| LSI 32 kHz | 내부 저속 RC | ±5% | 워치독 |
| LSE 32.768 kHz | 외부 크리스털 | 정밀 | RTC |
| HSI48 | 내부 48 MHz | | USB, 난수 발생기 |

- **HSE 권장**: ±1%와 20 ppm은 약 500배 차이, PWM 주파수·샘플링 주기·기록 시간 기준이 모두 이 클럭에서 나옴
- UART 115200 정도는 HSI로도 충분 (bring-up 단계에서는 HSI도 무방)

### 7-2. PLL

| 칸 | 의미 |
|---|---|
| PLL Source Mux | HSI / HSE 중 PLL 입력 선택 |
| /M (PLLM) | 입력 분주 → VCO 입력 (허용 범위 있음) |
| ×N (PLLN) | 곱해서 VCO 주파수 생성 (허용 범위 있음) |
| /R (PLLR) | 시스템 클럭(PLLCLK) 출력 |
| /P (PLLP) | ADC 등 주변장치 출력 |
| /Q (PLLQ) | FDCAN, USB, I2S 등 출력 |

- 170 MHz 예
  - HSE: 24 MHz ÷ 6 = 4 MHz → × 85 = 340 MHz → ÷ 2 = **170 MHz**
  - HSI: 16 MHz ÷ 4 = 4 MHz → × 85 = 340 MHz → ÷ 2 = **170 MHz**
- HCLK 칸에 170 입력 후 Enter → CubeMX가 M, N, R 자동 계산
- 범위를 벗어난 칸은 빨간색, **빨간 칸 없으면 정상**

### 7-3. 시스템 클럭과 버스

| 칸 | 의미 | 권장 |
|---|---|---|
| System Clock Mux | SYSCLK 원천 (HSI/HSE/PLLCLK) | PLLCLK |
| SYSCLK | 칩 전체 기준 | 170 MHz |
| AHB Prescaler → HCLK | CPU, 메모리, DMA, CORDIC | /1 |
| APB1 Prescaler → PCLK1 | 저속 주변장치 (일부 타이머, UART, I2C) | /1 |
| APB2 Prescaler → PCLK2 | 고속 주변장치 (TIM1, TIM8, SPI1) | /1 |
| APB Timer clocks | 타이머 입력 클럭 | 170 MHz |
| Cortex System timer | SysTick 입력 | /1 |

- **타이머 클럭 2배 규칙**: APB 분주 /1이면 타이머 = PCLK, /2 이상이면 타이머 = PCLK × 2
- G4는 APB도 170 MHz까지 가능 → 전부 /1이면 모든 타이머 170 MHz로 계산 단순
- 예: 20 kHz 중앙 정렬 PWM → 170 MHz ÷ (2 × 20 kHz) = 4250 카운트 (듀티 4250단계)

### 7-4. 주변장치 클럭 선택기

- LPUART1: PCLK1 기본
- ADC12 / ADC345: SYSCLK 또는 PLLP, ADC 최대 클럭 제한 → 경고 시 분주 조정
- MCO: 내부 클럭 핀 출력 (측정용, 지금은 끔)
- CSS: HSE 정지 시 HSI 전환 + 인터럽트, 모터 단계에서 PWM 안전 정지와 연계 권장

### 7-5. 화면에 안 보이지만 자동 설정되는 것

- 전압 스케일링: 170 MHz는 Range 1 Boost (`HAL_PWREx_ControlVoltageScaling(PWR_REGULATOR_VOLTAGE_SCALE1_BOOST)`)
- 플래시 대기 상태: CPU가 플래시보다 빨라 읽기 대기 필요, G4는 170 MHz에서 4 wait state로 동작 (이전 문서의 8 WS에서 재평가로 감소)

---

## 8. Project Manager

### 8-1. Project

| 항목 | 설정 |
|---|---|
| Project Name | `g474_bringup` |
| Project Location | 한글·공백 없는 경로 |
| Toolchain / IDE | STM32CubeIDE (VS Code 버전이면 CMake) |
| Generate Under Root | 체크 |
| Firmware Package | 최신 그대로, 이후 함부로 변경하지 않음 |

### 8-2. Code Generator

| 옵션 | 설정 | 이유 |
|---|---|---|
| Copy only the necessary library files | 선택 | 프로젝트 가벼움 |
| Generate peripheral initialization as a pair of .c/.h per peripheral | 체크 | `gpio.c`, `usart.c`처럼 분리, 나중에 PWM·ADC 추가 시 정리 쉬움 |
| Keep User Code when re-generating | **켜기** | USER CODE 영역 보존 |
| Backup previously generated files when re-generating | **끄기** | Git이 더 확실한 백업, 백업 폴더가 소스 안에 생기면 중복 정의 빌드 에러 가능 |
| Delete previously generated files when not re-generated | **켜기** | 끈 주변장치의 옛 파일 삭제 (남으면 HAL 모듈이 없어 컴파일 에러) |
| Set all free pins as analog | 선택 | 노이즈·전력 감소, 지금은 꺼도 무방 |

- Delete 옵션 주의: 삭제되는 파일의 USER CODE도 같이 사라짐 (Keep User Code로도 보호 안 됨) → 재생성 전 Git 커밋 필수

### 8-3. Advanced Settings

- 주변장치별 드라이버 HAL / LL 선택
  - HAL: 쓰기 쉬움 (지금은 전부 HAL)
  - LL: 레지스터에 가까워 빠름, FOC 인터럽트처럼 시간이 중요한 곳은 나중에 LL 고려
- 초기화 함수 호출 순서: DMA가 UART·ADC보다 먼저 초기화돼야 함 (보통 CubeMX가 맞춰 줌)

---

## 9. 재생성 워크플로와 Git

### 9-1. USER CODE 영역

- 직접 쓴 코드는 반드시 `/* USER CODE BEGIN xxx */`와 `/* USER CODE END xxx */` 사이에 작성
- 영역 밖의 코드는 재생성 시 삭제됨

### 9-2. 재생성 순서 (CubeIDE 2.x)

1. Git 커밋 (현재 동작 상태 저장)
2. CubeMX에서 .ioc 수정 → GENERATE CODE (IDE에서 .ioc 더블클릭이 안 열릴 수 있어 CubeMX에서 직접 열기)
3. CubeIDE에서 프로젝트 우클릭 → Refresh (F5) → 빌드
4. `git diff`로 변경 확인 (예상치 못한 삭제, 내 코드 손실 여부)
5. 문제 시 `git restore`로 복원

### 9-3. Git에 올릴 것과 뺄 것

- 올림: `.ioc`, `Core/`, `Drivers/`, `.project`, `.cproject`, 링커 파일(`.ld`), 시작 코드
- 뺌: `Debug/`, `Release/`, `.metadata/` (`.gitignore`에 등록됨)

---

## 10. 디버깅 기초

- 연결 구조: PC → USB → ST-LINK V3E → SWD(PA13, PA14) → STM32G474
- 처음 디버그 시작 시 ST-LINK 펌웨어 업데이트를 권하면 진행 (디버거 칩 펌웨어, 내 프로그램과 무관)
- 디버그 실행 후 첫 줄에서 멈춤 → Resume (F8)
- 멈춘 것 같을 때: Pause → `Error_Handler`(설정 오류) 또는 `HardFault_Handler`(잘못된 메모리 접근)에 멈췄는지 확인
- 실행 중 변수 확인: Live Expressions
- SWD 핀을 잘못 막았을 때: 연결 설정에서 **Connect under reset** 선택 (리셋 직후 PA13, PA14는 기본으로 디버그 핀이라 프로그램이 핀을 바꾸기 전에 연결 가능)
- 3단계 자작 보드: 별도 디버거(STLINK-V3MINIE 등) 필요, **SWD 커넥터(SWDIO, SWCLK, GND, 3.3 V, NRST) 필수**

---

## 11. RTOS를 쓸 때 Timebase

- HAL(1 ms 시계, 타임아웃)과 FreeRTOS(스케줄러 tick)가 둘 다 SysTick 사용
- 같이 쓰면 생기는 문제
  1. RTOS가 SysTick을 최저 우선순위로 둠 → 높은 우선순위 인터럽트 안에서 HAL 타임아웃이 흐르지 않아 멈춤
  2. 스케줄러 시작 전 SysTick 미동작 → 초기화 중 `HAL_Delay()`가 끝나지 않을 수 있음
  3. tickless idle이 SysTick을 멈추면 HAL 시간도 멈춤
- 해결: SysTick은 RTOS에, HAL 시간 기준은 TIM6·TIM7 같은 기본 타이머로 이동 (CubeMX도 경고 표시)
- 1단계는 RTOS 없이 "PWM·ADC 인터럽트에서 FOC + 메인 루프에서 통신" 구조
- RTOS를 써도 FOC 전류 루프(20 kHz)는 RTOS tick(보통 1 ms)보다 빨라 최고 우선순위 하드웨어 인터럽트로 유지

---

## 12. 모터 제어 단계에서 쓸 주변장치

| 주변장치 | 용도 |
|---|---|
| TIM1 (고급 타이머) | 3상 상보 PWM, 데드타임, 과전류 시 즉시 차단하는 Break 입력 |
| ADC (Injected) | TIM1 PWM 중앙에 동기한 전류 샘플링 |
| OPAMP, COMP | 내장 증폭기·비교기, 전류 증폭과 빠른 과전류 감지 |
| CORDIC | sin·cos·atan2 하드웨어 가속 (Park 변환, 각도 계산) |
| SPI | AS5048A 엔코더 읽기 |
| DMA + LPUART1 | CPU 부담 없는 데이터 전송 |
| HRTIM | 184 ps 분해능 고해상도 타이머, 3단계 GaN 고주파 PWM |
| CSS | 크리스털 고장 시 안전 정지 |

- 안전 원칙: 드라이버 Enable 초기값 Low, PWM은 Break 입력과 연결, 안전 신호는 외부 저항으로 기본값 고정

---

## 13. 생성 전 체크리스트

- [ ] SYS: Debug = Serial Wire, Wake-Up 1~5 해제, Timebase = SysTick
- [ ] RCC: HSE = Crystal/Ceramic Resonator (PF0, PF1 초록), LSE = Disable
- [ ] BSP(HMI) 항목 전부 해제, demonstration code 해제
- [ ] LPUART1: Asynchronous, 115200, 8N1, 핀 PA2/PA3, 플로우 제어 Disable
- [ ] PA5 = GPIO_Output `LD2` (Low, No pull, Low speed), PC13 = GPIO_Input `B1` (No pull)
- [ ] VREFBUF = Disable
- [ ] Clock: HCLK 170 MHz, 빨간 칸 없음
- [ ] Project Manager: 이름, 한글 없는 경로, Toolchain, Generate Under Root
- [ ] Code Generator: 필요한 라이브러리만, .c/.h 분리, Keep User Code 켜기, Backup 끄기, Delete 켜기

---

## 14. 참고 자료

- [UM2505 STM32G4 Nucleo-64 boards (MB1367) user manual](https://www.st.com/resource/en/user_manual/um2505-stm32g4-nucleo64-boards-mb1367-stmicroelectronics.pdf): 보드 구성, 24 MHz HSE, 32.768 kHz LSE
- [STM32CubeIDE 2.0.0 released (ST Community)](https://community.st.com/t5/stm32cubeide-mcus/stm32cubeide-2-0-0-released/m-p/857110): CubeMX 분리 공지
- [STM32CubeIDE for Visual Studio Code (ST)](https://www.st.com/en/development-tools/stm32vscode.html): VS Code 버전 기능
- [LPUART1 "IP under HMI BSP driver control" (ST Community)](https://community.st.com/stm32-mcus-embedded-software-32/hal-uart-transmit-works-hal-uart-transmit-it-does-nothing-and-breaks-printf-151673): BSP 해제와 PA2/PA3 재지정 방법
- [STM32G474 Flash wait states at 170 MHz (ST Community)](https://community.st.com/t5/stm32-mcus-products/stm32g474-flash-wait-states-at-170mhz-cpu-clock/td-p/236710): 170 MHz 4 WS
- [Cannot start HSE on G474RE Nucleo board (ST Community)](https://community.st.com/t5/stm32-mcus-boards-and-hardware/cannot-start-hse-on-g474re-nucleo-board/td-p/811849): HSE 크리스털 사양과 솔더 브리지 설정

## AI 활용

- 이 문서는 CubeMX 설정 중 Claude에게 질문한 내용(개발 환경, BSP, Board/MCU Selector, SYS·RCC·GPIO·LPUART 설정, 클럭 화면, UART 프레임·엔디안·플로우 제어, VREFBUF, RTOS Timebase, 코드 생성 옵션)을 Claude가 정리하고 필요한 내용을 보충한 것
- 보드 사양과 도구 변경 사항은 ST 문서와 커뮤니티 공지로 확인
