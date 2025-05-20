Testing Page for Table of Parameters & Processing Steps

| Parameter | Default | Scope | Code Location | Description |
|-----------|---------|--------|----------------|-------------|
| sample_rate | 2560000 | device | rtl_airband.h:65 | Defines the ADC sample rate in samples per second (Hz) used to capture raw IQ data.<br>Must be supported by the RTL-SDR hardware (typically 225001 to 3000000 Hz).<br>Higher sample rates allow for greater frequency coverage and fidelity, but increase CPU and disk I/O.<br>Used to calculate decimation down to the WAVE_RATE for audio extraction. |
| gain | platform-dependent | device | config.cpp:parse_devices() | Defines the tuner gain in decibels (dB).<br>Exact values depend on the RTL-SDR chipset (e.g., R820T2), with typical values ranging from 0 to 49.6.<br>Too high gain causes distortion and saturation; too low loses weak signals.<br>You can use the tool `rtl_test -d <n>` to query supported gain values for a specific device. |
| squelch_snr_threshold | 1 | channel | squelch.cpp + config.cpp | Signal-to-noise ratio (SNR) threshold above which a signal is considered active.<br>If the computed SNR of the input is below this threshold, squelch remains closed (muted).<br>A value of 0.0 disables SNR squelch; typical values range from 0.2 to 3.0.<br>Too high a threshold will suppress weak transmissions entirely. |
