# CNFX Dev ToF 1

*2026-04-11 - 2026-04-12*

Time of flight sensor 1 for the cnfx series

## IC List

- STM32F103C8T6 (Main MCU)
- HT7533 (MCU 3v3 LDO)
- SN65HVD230DR (CAN transceiver)
- WS2812B (RGB addressable led)
- TPS259472 (+5V input efuse)
- VL53L0x (ToF ranging sensor)

## Related repositories

- [Valrobotik/cnfx-can](https://github.com/Valrobotik/cnfx-can) (shared CNFX CAN library)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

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
