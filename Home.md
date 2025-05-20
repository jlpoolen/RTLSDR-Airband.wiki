# Table of Variables Affecting Audio
Below is a table of all variables, user provided and/or hard-coded, that affect or alter the IQ stream coming in from an RTL-SDR dongle.  The purpose of this table is to help understand what processing occurs at what stage.

| Parameter | Default | Scope | Code Location | Description |
|-----------|---------|--------|----------------|-------------|
| sample_rate | 2560000 | device | rtl_airband.h:65 | Defines the ADC sample rate in samples per second (Hz) used to capture raw IQ data. Must be supported by the RTL-SDR hardware (typically 225001 to 3000000 Hz). Higher sample rates allow for greater frequency coverage and fidelity, but increase CPU and disk I/O. Used to calculate decimation down to the WAVE_RATE for audio extraction. |
| gain | platform-dependent | device | config.cpp:parse_devices() | Defines the tuner gain in decibels (dB). Exact values depend on the RTL-SDR chipset (e.g., R820T2), with typical values ranging from 0 to 49.6. Too high gain causes distortion and saturation; too low loses weak signals. Use the tool `rtl_test -d <n>` to query supported gain values for a specific device. |
| centerfreq | required | device | config.cpp:parse_devices() | The tuning frequency in Hz for the SDR device. All channel frequencies must lie within the passband around this center frequency. Usually set to the target channel frequency for single-channel monitoring. |
| freq | required | channel | config.cpp:parse_channels() | The actual channel frequency (in Hz) to demodulate within the center frequency's passband. Determines which portion of the IQ stream is isolated and passed to the demodulator. |
| modulation | "am" | channel | config.cpp:parse_channels() | Specifies the demodulation scheme. Supported values: `"am"` (always available), `"nfm"` (if compiled with -DNFM). Controls how the IQ data is converted into audio. |
| squelch_threshold | -60 | channel | config.cpp:parse_channels() | Power-based squelch threshold in dBFS. Signals weaker than this are muted. Useful to suppress background noise in absence of real transmissions. |
| squelch_snr_threshold | 1.0 | channel | squelch.cpp + config.cpp | Signal-to-noise ratio (SNR) threshold above which a signal is considered active. If the computed SNR is below this value, the audio stream is suppressed. Set to 0.0 to disable. Typical values range from 0.2 to 3.0. |
| highpass | 100 | channel | config.cpp:parse_channels() | Applies a high-pass filter to audio after demodulation. This removes low-frequency noise (e.g., hum, rumble). Value is in Hz. Use -1 to disable. Applied at PCM audio stage. |
| lowpass | 2500 | channel | config.cpp:parse_channels() | Applies a low-pass filter to audio after demodulation. This attenuates high-frequency hiss or out-of-band artifacts. Value is in Hz. Use -1 to disable. Applied at PCM audio stage. |
| high_pass | -1 | channel | config.cpp:parse_channels() | Legacy variant or alternative name for `highpass`. Internally resolved to `highpass` filter setting if present. Not well-documented, but code suggests equivalence. |
| low_pass | -1 | channel | config.cpp:parse_channels() | Legacy variant or alternative name for `lowpass`. Internally resolved to `lowpass` if specified. Prefer using `lowpass` in current configurations. |
| WAVE_RATE | 8000 | global (audio) | rtl_airband.h:70 | Defines the final audio sample rate used for audio encoding. This project has chosen 8 kHz as the default. If compiling with `-DNFM`, value is raised to 16000 by default. Must align with MP3 encoder and PCM writer expectations. |
| WAVE_LEN | 2 * WAVE_BATCH + AGC_EXTRA | global (audio) | rtl_airband.h:75 | Length in samples of audio buffers used for squelch, AGC, and encoding batching. Dependent on WAVE_RATE and internal batching parameters. Defines how many samples are processed per buffer cycle. |

Table prepared May 20, 2025, based on:
`commit 980e4379e85ef725f01ca1dbaf8ea683d2ecf074 (HEAD -> main, origin/main, origin/HEAD)`
`Merge: 21a8caf fe9e939`
`Author: Gabe Schine <gabeschine@users.noreply.github.com>`
`Date:   Wed Mar 26 13:24:29 2025 -0400`

    `Merge pull request #510 from rtl-airband/gs/fix-stereo-mp3`
    
    `Delay initialization of lame (mp3) context until after config parsing is complete`


