\# STM32 Smart PWM Controller



AD2 아날로그 입력(0\~3.3V)을 1 kHz ADC+DMA로 취득해 20 kHz PWM 듀티를 실시간 제어하고, 과전압 경고 및 비상 정지 상태를 UART로 모니터링하는 시스템입니다.



\## 1. 스펙 (주변장치 및 핵심 설정)

\* \*\*MCU:\*\* STM32F103RB (실보드) / STM32F103C8 (Proteus 시뮬레이션), SYSCLK 72 MHz (HSE 8 MHz, PLL x9)

\* \*\*ADC (필수):\*\* `ADC1\_IN0 (PA0)`, `TIM3 TRGO` 트리거 기반 1 kHz 샘플링 (`PSC = 71`, `ARR = 999`)

\* \*\*PWM (필수):\*\* `TIM1\_CH1 (PA8)`, 20 kHz 출력 (`PSC = 0`, `ARR = 3599`, 분해능 약 11.8 bit)

\* \*\*UART (필수):\*\* `USART2 (PA2/PA3)`, 115200 bps, 8N1 (`BRR = 0x0139`)

\* \*\*DMA (후보 1):\*\* `DMA1 Channel 1`, Circular 모드, Half Word(16-bit) 자동 전송

\* \*\*GPIO (후보 2):\*\* `PA5` (과전압 경고 LED), `PB0` (EXTI0 비상 정지 버튼), `PB1` (1 kHz 샘플링 주기 검증용 토글 핀)



\## 2. 동작 요약

1\. `TIM3`가 1 ms(1 kHz)마다 트리거를 발생시키면 `ADC1`이 `PA0` 전압을 변환하고 `DMA`가 메모리(`adc\_val`)에 자동 저장합니다.

2\. 변환 완료 콜백(`HAL\_ADC\_ConvCpltCallback`)에서 `PB1` 핀을 토글(AD2 실측 시 500 Hz 구형파)하고, 입력 전압에 비례해 `TIM1\_CH1`의 20 kHz PWM 듀티(0\~100%)를 갱신합니다.

3\. 입력 전압이 3.0 V 이상이면 과전압으로 판단해 `PA5` 경고 LED를 점등합니다.

4\. `PB0` 버튼을 누르면 외부 인터럽트(`EXTI0`)가 발생해 정상 제어 모드와 비상 정지 모드(PWM 0% 강제 차단)를 전환합니다.

5\. 메인 루프에서 200 ms마다 현재 모드, ADC 원시값, 환산 전압(V), PWM 듀티(%)를 `USART2`로 PC 터미널에 출력합니다.



\## 3. 시연 동영상 링크

\* \*\*YouTube:\*\* (촬영 후 링크 추가 예정 / 공개 방식: 일부 공개 또는 전체 공개)

