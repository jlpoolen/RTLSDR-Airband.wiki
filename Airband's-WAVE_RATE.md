# 🎧 Understanding `WAVE_RATE` and Audio Sample Rate Selection

## 🎯 Purpose of constant `WAVE_RATE`

Airband's constant `WAVE_RATE` defines the sample rate at which demodulated audio is processed within RTLSDR-Airband. It is the rate at which decoded audio (typically from AM or NFM sources) is outputted as raw PCM samples and ultimately encoded to MP3 or other formats.

This rate is distinct from the device's `sample_rate` (IQ data input). After IQ demodulation and filtering, the signal is downsampled to `WAVE_RATE` for audio handling.

---

## 📏 Signal Theory and Nyquist

To avoid aliasing, the **Nyquist theorem** states that a signal must be sampled at least **twice its highest frequency**:

- For voice signals up to 4 kHz → minimum sample rate = 8 kHz
- Higher sample rates improve fidelity, reduce filter design constraints, and allow capturing more of the signal's nuance

---

## 📡 Aviation Context

- Civil aviation voice communications in VHF typically occupy **300 Hz to 3400 Hz**
- Transmitted using **AM modulation** over **25 kHz** or **8.33 kHz** channel spacing
- Voice quality is intentionally narrowband, prioritizing intelligibility and robustness over fidelity
- Aviation communications often have high noise, fading, and distortion due to multipath, terrain, or distance

| Spec | Value |
|------|-------|
| Typical audio bandwidth | 300–3400 Hz |
| Max energy concentration | 300–3000 Hz |
| ICAO recommended SSB BW | 3.1 kHz |
| Common channel spacing | 25 kHz or 8.33 kHz |

---

## 🎧 Practical Implications

| Use Case              | Recommended `WAVE_RATE` | Notes |
|-----------------------|-------------------------|-------|
| Live streaming        | `8000` Hz               | Minimum usable rate for AM voice |
| Human listening       | `12000`–`16000` Hz      | Improves intelligibility and clarity |
| AI/ASR transcription  | **`16000` Hz or higher**| Most ASR models (e.g., Whisper, DeepSpeech) are trained on 16kHz |

**Important:** While 8 kHz matches traditional telephony and aviation specs, AI transcription **significantly benefits** from 16 kHz audio input. Many models are trained on datasets like LibriSpeech, which use 16 kHz sampling.

---

## 🛠️ Changing `WAVE_RATE`

By default, `WAVE_RATE` is set via preprocessor directives in:

```cpp
// File: src/rtl_airband.h
#ifdef NFM
#define WAVE_RATE 16000
#else
#define WAVE_RATE 8000
#endif
````

To raise the audio fidelity:

1. Edit `src/rtl_airband.h`:

   ```cpp
   #define WAVE_RATE 16000
   ```

2. Recompile:

   ```bash
   cd /usr/local/src/RTLSDR-Airband/build
   make clean && make -j$(nproc)
   ```

3. If you're exporting PCM manually or decoding WAV, make sure the sample rate is aligned:

   * e.g., Audacity import → `Signed 16-bit PCM`, mono, **16,000 Hz**

---

## 🧠 Future Considerations

* Should `WAVE_RATE` be a configurable setting in `rtl_airband.conf`?
* Could different `WAVE_RATE` values be used for different outputs (e.g., Icecast vs. file)?
* Could AI-tailored outputs be enabled only for specific channels or during post-processing?

---

## 📚 References

* [[ITU-T G.711 standard on voice encoding](https://www.itu.int/rec/T-REC-G.711)](https://www.itu.int/rec/T-REC-G.711)
* ICAO Annex 10: Aeronautical Telecommunications, Vol III
* Whisper ASR: [https://github.com/openai/whisper](https://github.com/openai/whisper)
* DeepSpeech ASR: [https://github.com/mozilla/DeepSpeech](https://github.com/mozilla/DeepSpeech)

---

*Last updated: `2025-05-20` by ChatGPT* & John Poole

