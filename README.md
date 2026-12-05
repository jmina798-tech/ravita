\# STM32 Smart PWM Controller



AD2 아날로그 입력(0\~3.3V)을 1 kHz ADC+DMA로 취득해 20 kHz PWM 듀티를 실시간 제어하고, 과전압 경고 및 비상 정지 상태를 UART로 모니터링하는 시스템입니다.



\## 1. 스펙 (주변장치 및 핵심 설정)

\* \*\*MCU:\*\* STM32F103RB (실보드) / STM32F103C8 (Proteus 시뮬레이션), SYSCLK 72 MHz (HSE 8 MHz, PLL x9)

\* \*\*ADC (필수):\*\* `ADC1\_IN0 (PA0)`, `TIM3 TRGO` 트리거 기반 1 kHz 샘플링 (`PSC = 71`, `ARR = 999`)

\* \*\*PWM (필수):\*\* `TIM1\_CH1 (PA8)`, 20 kHz 출력 (`PSC = 0`, `ARR = 3599`, 분해능 약 11.8 bit)

\* \*\*UART (필수):\*\* `USART2 (PA2/PA3)`, 115200 bps, 8N1 (`BRR = 0x0139`)

\* \*\*DMA (후보 1):\*\* `DMA1 Channel 1`, Circular 모드, Half Word(16-bit) 자동 전송

\* \*\*GPIO (후보 2):\*\* `PA5` (과전압 경고 LED), `PB0` (EXTI0 비상 정지 버튼), `PB1` (1 kHz 샘플링 주기 검증용 토글 핀)



## 2. 동작 요약

1. `TIM3`가 1 ms(1 kHz)마다 트리거를 발생시키면 `ADC1`이 `PA0` 전압을 변환하고 `DMA`가 메모리(`adc_buf[1]`)에 자동 저장합니다.

2. 메인 루프에서 `adc_buf[0]` 값(0~4095)에 비례해 `TIM1_CH1`의 20 kHz PWM 듀티(`CCR1`, 0~3599)를 실시간 갱신합니다.

3. `PA5` 동작 상태 표시 LED를 통해 시스템 동작 상태를 표시합니다.

4. `tx_flag` 주기에 맞춰 `ADC`, `Duty`, `Stop` 상태 문자열을 구성해 `USART2` (`115200 bps`, 8N1)로 시리얼 출력하며, Proteus 시뮬레이션(`RV1` 조절 및 가상 오실로스코프·가상 터미널)과 Nucleo-F103RB + AD2 계측으로 동작을 검증했습니다.



## 3. 시연 동영상 링크

- https://youtu.be/rA93FzANRtY (비공개, `sckim@hknu.kr` 공유)
