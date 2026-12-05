# AVR development (ITI Embedded Systems)

Projects from the Information Technology Institute's embedded systems programme, written in C
for the **ATmega32** (8 MHz) with a layered driver architecture:

| Layer | Contents |
| --- | --- |
| `LIB` | `STD_TYPES.h`, `BIT_MATH.h` |
| `MCAL` | DIO, ADC, external interrupts (EXTI), global interrupt enable (GIE), timers, SPI, UART, I2C, EEPROM |
| `HAL` | LCD, keypad, seven-segment display, DC motor, servo, ultrasonic sensor |
| `APP` | Each project's `main.c` |

## Projects

- **Drivers and peripherals:** `DIO_Driver`, `ADC_Driver`, `EXTI_Driver`, `Timers`, `SPI`,
  `SPI_Slave`, `UART`, `UART_Reciever`, `LCD`, `keyPad`, `sevenSegment`, `LED`, `Relay`,
  `optoCouplers`, `servo`, `stepperMotor`, `DC_Motor`
- **Applications:** `Calculator` (keypad + LCD), `Safe` (a keypad and LCD lock),
  `GarageDoorOpener` and `GarageDoorOpener2` (ultrasonic sensor + servo), and `transmitter` /
  `reciever` (two boards talking over UART)

Each folder is an Eclipse (AVR plugin) project: import it with *File › Import › Existing
Projects into Workspace*. Build output and Eclipse workspace metadata are not tracked.
