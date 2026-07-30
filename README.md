# CNFX Dev ToF 1

Time of flight sensor 1 for the cnfx series

## IC List

- STM32F103C8T6 (Main MCU)
- HT7533 (MCU 3v3 LDO)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- TPS259472 (+5V input efuse)
- VL53L0x (ToF ranging sensor)

## Top preview

<img width="1492" height="532" alt="image" src="https://github.com/user-attachments/assets/c9a6dbd5-4f15-4a1e-89b1-9c63f2d366dc" />

## Preview 3d render

<img width="1502" height="730" alt="image" src="https://github.com/user-attachments/assets/85bcc592-3b8e-4a1e-9025-9876c031a490" />

## Pin definitions

```c
#define I2C_SDA_PIN PB7
#define I2C_SCL_PIN PB6
#define TOF_INT_PIN PC13
#define TOF_XSHUT_PIN PB5

#define CAN_TX_PIN PA12
#define CAN_RX_PIN PA11
#define CAN_STATUS_PIN PA15

#define RGB_PIN PB9
#define ILM_PIN PB0

#define SEL_0_PIN PA5
#define SEL_1_PIN PA6
#define SEL_2_PIN PA7
```
