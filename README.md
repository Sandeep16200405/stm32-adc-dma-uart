# STM32 ADC Triggered by TIM2 using DMA with UART Output

## 📌 Overview
This project demonstrates ADC data acquisition on the **STM32F411 (Black Pill)** using:
- TIM2 as an external trigger (100 Hz)
- ADC1 with DMA in circular mode
- UART (USART1) to display results on PuTTY

The design avoids UART transmission inside interrupts for stability.

---

## ⚙️ Hardware Used
- STM32F411CEU6 (Black Pill)
- USB–TTL converter
- Potentiometer / analog signal source

---

## 🔌 Pin Configuration

| Peripheral | Pin |
|----------|-----|
| ADC1_IN0 | PA0 |
| USART1_TX | PA9 |
| USART1_RX | PA10 |
| GND | GND |

---

## ⏱️ Timer Configuration (TIM2)

- Clock Source: Internal
- Prescaler: 15999
- Period: 9
- Trigger Output (TRGO): Update Event
- Trigger Frequency: **100 Hz**

---

## 📡 ADC Configuration

- Resolution: 12-bit
- External Trigger: TIM2 TRGO (Rising Edge)
- DMA Mode: Circular
- Channel: ADC1_IN0

---

## 🔁 Data Flow
  
TIM2 → ADC1 → DMA → Memory → UART → PuTTY

## 🖥️ UART Output

- Baud Rate: 115200
- Data Bits: 8
- Stop Bits: 1
- Parity: None

Example OUTPUT:

ADC[0] = 625
ADC[1] = 744
ADC[2] = 618
ADC[3] = 735
ADC[4] = 639
ADC[5] = 749
ADC[6] = 647
ADC[7] = 711
----------------


## 🧠 Key Learning Outcomes
- Timer-triggered ADC sampling
- DMA-based data transfer
- Safe UART communication outside interrupt context
- STM32 clock and peripheral configuration




## 👨‍🎓 Author
**Ravutla Venkata Sai Sandeep Sastry**

---

## 📜 License
This project is for educational purposes.
