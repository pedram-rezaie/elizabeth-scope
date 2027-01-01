<img width="2560" height="1369" alt="Oscilloscope 12_7_2026 12_54_59 PM" src="https://github.com/user-attachments/assets/24b5e70f-a751-461a-a8e8-5234ad10b5d6" />

<img width="2560" height="1369" alt="Oscilloscope 12_7_2026 12_53_49 PM" src="https://github.com/user-attachments/assets/0614da6b-2a27-46d2-9a2d-57f32a1c35ac" />

# Elizabeth scope: PC software

The PC side of the Elizabeth oscilloscope, Windows only for now. You can set the input gain, both DACs and the ADC clock, start a capture and look at the result.

## Install and run

Needs Python 3.9 or newer.

In PowerShell:
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

There is no driver to install, Windows loads WinUSB by itself. If the board isn't plugged in, `main.py` stops with `scope not found`.

## Using the GUI

Every box has its own set button, and each button only changes its own box. The enable field of a box has to be 1, otherwise the STM ignores that box.

- mux: input gain x1 to x8.
- DAC1 (PA4): DC level, optionally with the built-in triangle on top. Values in volts, 0 to 3 V. The amplitude is from 0 to top (peak-to-peak), the real amplitude is half of it. "dac1 off" turns the channel off.
- DAC2 (PA5): function generator, sine / square / triangle / sawtooth at 1 MS/s. Amplitude is the peak, in volts. Set "new table" to 1 to upload a new waveform and "enable" to 1 to play it. "dac2 off" turns the channel off.
- ADC clock: sample rate = 168 MHz / (ARR + 1), ARR 9 gives 16.8 MHz. CCR2 (0 to ARR) is the point in the clock period where the DMA reads PD0:PD7; above ARR the DMA never fires and the capture hangs. PA8 speed sets the output edge speed of the clock pin. The ADC doesn't work below about 1 MHz.
- capture: burst capture only for now. The continuous modes are placeholders and show a warning.

The plots show the raw data: x is the sample index, y is the ADC number (0 to 255). "signal viewer" in the toolbar opens the full viewer window.

The USB messages are described in [`PROTOCOL.md`](PROTOCOL.md).

## Limits

- Burst capture only, 122624 samples per capture.
- No volts on the y axis yet, raw ADC numbers only.
- No FFT yet.
