# Elizabeth scope: firmware

Firmware for the STM32F407VGT6 on the Elizabeth board, written directly on the registers from RM0090.

## Build

Needs the xPack `arm-none-eabi-gcc` toolchain on the PATH. From Git Bash:
```
cd firmware
bash build.sh
```
The output is `firmware.elf`. Flashing with OpenOCD over SWD is in `flash_commands.txt`.

## Pins

| Pin | Use |
|---|---|
| PA8 | ADC clock, TIM1_CH1 (AF1), 50% PWM |
| PD0:PD7 | ADC data in. Wired reversed: PD0 is the ADC MSB, PD7 the LSB |
| PA4 | DAC1: DC level with optional triangle |
| PA5 | DAC2: waveform generator |
| PB4, PB5, PB6 | input mux select (gain x1 to x8) |
| PB0 | status LED, open drain, active low. Blinks when idle, solid while waiting for a DAC2 table |
| PA11, PA12 | USB D- / D+ (OTG_FS, USB-C, no bridge chip) |
| PA13, PA14 | SWD |

## Memory

| Region | Address | Size | Holds |
|---|---|---|---|
| FLASH | 0x08000000 | 1024K | code, constants, `.data` load image |
| CCM | 0x10000000 | 64K | stack (top 0x10010000), `.data`, `.bss` |
| RAM | 0x20000000 | 120K | capture buffer (`.dma_input`) |
| DACRAM | 0x2001E000 | 8K | DAC2 table (`.dac_table`) |

The DMA can't reach CCM, so everything the DMA touches lives in RAM or DACRAM, and everything else lives in CCM.

## How it works

The PC sends a 64-byte command on EP1 OUT. The USB interrupt copies it into `cmd_buf`, checks the magic word and sets a flag. The main loop then runs `command_read()`, which applies each section whose update / enable bit is set: mux, DAC1, DAC2, ADC clock, capture. The full message layout is in [`software/PROTOCOL.md`](../software/PROTOCOL.md).

TIM1 runs at 168 MHz. CH1 outputs the ADC clock on PA8, ARR sets the sample rate (ARR 9 = 16.8 MHz). CH2 has no pin; its compare event is the DMA request, so CCR2 sets where in the clock period the data pins are read.

DMA2 Stream 2 Channel 6 (TIM1_CH2) reads the `GPIOD` input register one byte per request, packs 4 samples per word through the FIFO and writes to RAM in double buffer mode, 2 x 61312 bytes. When the second half is full, the DMA interrupt stops the stream and sets a flag. `burst_capture()` waits for that flag, then sends all 122624 bytes on EP1 IN followed by a zero-length packet.

For DAC1, TIM6 triggers the built-in triangle generator, centered on the DC value.

For DAC2, DMA1 Stream 6 Channel 7 plays a table of up to 4096 samples from DACRAM into the DAC in circular mode, triggered by TIM7 (ARR 83 = 1 MS/s). The table is built on the PC and uploaded after a zero-length packet handshake.
