# 04 — Electret microphone selection and test conditions

**Decision rule.** Compare analog microphone sensitivity only after matching the reference, bias circuit, incident sound field and measurement point. Verify the assembled port and the electrical headroom separately. A similar outline does not establish interchangeability.

## 1. Specify the acoustic path

- [ ] Mark the wanted source, nuisance sources, operating distance and orientation on the enclosure drawing.
- [ ] Identify the acoustic inlets on the approved capsule drawing. For a directional capsule, preserve the designed front and rear paths. Check foam, gasket, mesh, adhesive and PCB clearances after compression.
- [ ] For an omnidirectional design, check the inlet and sealing just as carefully. The finished housing can change the response.
- [ ] Measure on-axis and off-axis output at the same distance and frequency, first in a controlled fixture and then in the assembled product.

## 2. Freeze the electrical setup

| Reference example | Directivity | Nominal body | Test supply | Test load | Test temperature |
| --- | --- | --- | --- | --- | --- |
| [JC-MIC6027-UNI01](https://jiachuan-elec.com/en/products/jc-mic6027-uni01/) | Unidirectional | Ø6.0 × 2.7 mm | 1.5 V | 680 Ω | 20 ± 2 °C |
| [JC-MIC9750-UNI01](https://jiachuan-elec.com/en/products/jc-mic9750-uni01/) | Unidirectional | Ø9.7 × 5.0 mm | 1.5 V | 0.68 kΩ | 25 ± 2 °C |

Source: Jiachuan Electronics A0 specifications, page 2 for [6027](https://jiachuan-elec.com/assets/v1/v3/datasheets/jc-mic6027-uni01-datasheet.pdf) and [9750](https://jiachuan-elec.com/assets/v1/v3/datasheets/jc-mic9750-uni01-datasheet.pdf). Both specify 65 ± 5% relative humidity. The shared test load does not imply equal output impedance, sensitivity grade or mechanical fit.

- [ ] Record supply voltage, load resistor, measured capsule DC voltage, current, coupling network and input impedance. Keep the test load separate from the capsule output impedance.
- [ ] Verify polarity and terminal geometry from the drawing for the exact suffix. For JC-MIC9752-UNI01, refer to the approved drawing for termination. Do not infer it from the 9750.
- [ ] Disable automatic gain control, noise suppression and normalization for the baseline recording. Document preamp gain, bandwidth and clipping margin.

## 3. Compare sensitivity on a common basis

For an analog voltage sensitivity referenced to 1 V/Pa, use a calibrated 1 kHz tone at 1 Pa RMS (about 94 dB SPL). Measure RMS signal voltage at the specified output node before gain, or remove the known gain from the result.

| Illustrative sensitivity | Output at 1 Pa | Gain adjustment for the same target level |
| --- | --- | --- |
| −38 dBV/Pa | 12.59 mV RMS | Baseline |
| −42 dBV/Pa | 7.94 mV RMS | +4 dB |

Calculation: `V_rms = 10^(S_dBV_per_Pa / 20) × p_Pa`. The ratio is about 1.58. These are worked examples only. Neither value assigns a grade to either model above. Changing gain also scales input noise. Check quiet-room noise, peak speech and overload separately.

## 4. Decide from paired measurements

| Observation | Next controlled comparison |
| --- | --- |
| Output drops only after assembly | Repeat with the same capsule and fixture. Change one gasket or port feature at a time. |
| Both builds are quiet | Check the DC operating point and the signal before and after the coupling capacitor. |
| Buzz follows radio transmission | Compare radio on/off with the same acoustic stimulus. Inspect return paths, cable routing and RF filtering. |
| Similar on-axis level but poor rejection | Repeat the angular sweep and inspect the rear acoustic path. |

Record the exact part and lot, drawing revision, sensitivity grade and tolerance, fixture photo, source calibration, bias, raw voltage, gain, noise bandwidth, peak margin and pass criteria. Agree on limits with engineering before substitution.

[Further reading on ECM bias and assembly](https://jiachuan-elec.com/blog/electret-condenser-microphone-selection-bias-circuit/)
