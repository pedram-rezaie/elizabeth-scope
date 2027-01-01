# USB protocol

EP1 OUT (`0x01`) takes commands, EP1 IN (`0x81`) returns data. VID:PID is `1209:0001`.

Every command is exactly 64 bytes = 16 words of 32 bits, little endian. Every message carries all sections; a section is only applied when its update / enable bit is 1.

| Word | Bits | Meaning |
|---|---|---|
| 0 | 31:0 | magic `0x53430001` (also the protocol version), anything else and the message is ignored |
| 1 | 2:0 | mux pins PB4 / PB5 / PB6 (bit 0 = PB4) |
| 1 | 3 | mux update |
| 2 | 0 | DAC1 update |
| 2 | 1 | DAC1 turn off (needs update = 1) |
| 2 | 17:2 | DAC1 triangle amplitude, 12-bit, peak-to-peak |
| 3 | 31:0 | DAC1 triangle frequency in Hz |
| 4 | 0 | DAC1 triangle on |
| 4 | 16:1 | DAC1 DC value, 12-bit |
| 5 | 0 | DAC2 table update, a new table follows |
| 5 | 1 | DAC2 turn off (needs update = 1) |
| 5 | 2 | DAC2 update / start playing |
| 6 | 15:0 | TIM7 ARR for DAC2 (83 = 1 MS/s) |
| 6 | 31:16 | DAC2 table length, up to 4096 samples |
| 7 | 0 | capture enable |
| 7 | 2:1 | capture mode, 01 = burst (others are placeholders) |
| 8 | 0 | ADC clock update |
| 8 | 2:1 | PA8 speed: 00 low, 01 medium, 10 fast, 11 high |
| 9 | 15:0 | TIM1 ARR (ADC clock) |
| 9 | 31:16 | TIM1 CCR2 (DMA read point) |
| 10 to 15 | | unused |

## DAC2 table upload

Send the command with table update = 1, wait for a zero-length packet on EP1 IN, then send the table. The table is always 8192 bytes (4096 samples, uint16 little endian, 12-bit right aligned); unused samples are padding.

## Burst capture

After a command with capture enable = 1 and mode = burst, the scope fills its RAM and sends 122624 bytes on EP1 IN, followed by a zero-length packet. One byte is one sample, in time order. The ADC data pins are wired reversed (PD0 is the ADC MSB), so every byte arrives bit reversed; `bit_reverse()` in `control_functions.py` flips them back.
