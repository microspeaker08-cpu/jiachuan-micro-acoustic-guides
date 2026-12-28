# 1511 Miniature Speakers: Solder Pads vs Spring Contacts

**Answer first:** the two 1511 models below are different bare speaker drivers. Their nominal body size does not establish equal installed height, compatible electrical contacts or equal acoustic output.

## 1. Identify the exact part

| Item | Spring-contact version | Solder-pad version |
| --- | --- | --- |
| Official model | JC-SPK1511-MF02-8R0P7W-SC | JC-SPK1511-MF03-8R1W |
| Nominal body size | 11 × 15 × 3.0 mm | 11 × 15 × 3.0 mm |
| Nominal impedance | 8 Ω | 8 Ω |
| Rated input power | 0.7 W | 1.0 W |
| Connection | Spring contacts | Product solder pads |
| Referenced datasheet | A0; mechanical drawing on PDF page 4 | A0; mechanical drawing on PDF page 5 |

MF03's 1.2 W maximum input power is a separate limit, not its continuous rated power. Set the amplifier and test conditions from the selected model's specification.

Both products need evaluation with the device's acoustic cavity and sound outlet. Neither is the enclosed BOX module discussed in [Guide 01](01-24x15-vs-35x20-8ohm-1w-box-speakers.md).

## 2. Read the MF02 height datums correctly

The MF02 A0 drawing shows a **3.0 ± 0.2 mm body dimension** and a separate **3.8 ± 0.5 mm dimension from the outer spring-contact extremity to the opposite reference surface**.

These dimensions describe different boundaries. The 3.8 mm value is not automatically a required PCB-to-speaker gap, and the nearby 0.8 mm drawing callout is not an approved usable compression stroke.

Before selecting an installed contact position, obtain or confirm the working compression range, force and mating-contact requirements. Use the actual housing and board datums to check the complete tolerance stack. Include board deflection, pad alignment and retention. A visible spring projection alone does not establish a reliable working contact condition.

Verify electrical continuity at assembly extremes and after the project's vibration, handling and drop tests. Define these tests for the actual assembly rather than treating a component-level test as approval of the finished device.

## 3. Allow space for the MF03 soldered interface

The MF03 A0 mechanical drawing shows a **3.0 ± 0.2 mm body thickness**. Solder joints, added wires and strain relief need their own clearance wherever they extend beyond the body envelope.

Check pad position, polarity, the approved soldering process, lead routing and insulation. Prevent lead pull from loading a solder pad, and check that the assembly does not pinch wires or press against the diaphragm. Do not choose soldering temperature or dwell time by copying a different model's process.

Temporary soldered test wires in a demonstration do not redefine the supplied interface of either part. MF02 remains the spring-contact model; MF03 remains the solder-pad model unless a separately approved configuration says otherwise.

## 4. Do not turn the SPL table into a loudness ranking

The two A0 datasheets use different SPL conditions:

| Model | Listed SPL | Conditions in the specification |
| --- | --- | --- |
| MF02 | 89 ± 3 dB | 2.0 Vrms / 10 cm; average at 0.8, 1.0, 1.5 and 2.0 kHz. The SPL row does not specify the same 1 cc box condition as MF03. |
| MF03 | 94 ± 3 dB | 2 kHz, 2.83 Vrms / 10 cm, in a 1 cc box |

Do not subtract 89 from 94 and report a verified 5 dB advantage. Input voltage, frequency method and cavity conditions differ. Rated power also does not tell you which model sounds louder in the intended product.

For a design comparison, test both parts under a defined common method within their respective operating limits. Record the housing, sound path, terminal signal and voltage, microphone location, frequency method, mounting and ambient conditions. Keep the original datasheet figures attached to their original conditions.

## 5. Replacement and release checklist

1. Confirm the full SKU and drawing revision of the existing and proposed parts.
2. Verify body clearance and the complete installed interface envelope.
3. For MF02, confirm working contact position and reliable continuity; for MF03, validate the soldered joint, wire clearance and strain relief.
4. Check amplifier loading and model-specific input limits.
5. Compare acoustic results in the intended assembly and repeat the agreed reliability checks.

Changing from spring contacts to solder pads is an interface and assembly change. Treat it as a design review and sample-validation task, not a drop-in substitution based on the 1511 label.

## Official references

- [MF02 spring-contact product page](https://jiachuan-elec.com/en/products/jc-spk1511-mf02-8r0p7w-sc/)
- [MF02 A0 datasheet - electrical and acoustic table on PDF page 2; mechanical drawing on page 4](https://jiachuan-elec.com/assets/v1/v3/datasheets/jc-spk1511-mf02-8r0p7w-sc-datasheet.pdf#page=4)
- [MF03 solder-pad product page](https://jiachuan-elec.com/en/products/jc-spk1511-mf03-8r1w/)
- [MF03 A0 datasheet - electrical and acoustic table on PDF page 2; mechanical drawing on page 5](https://jiachuan-elec.com/assets/v1/v3/datasheets/jc-spk1511-mf03-8r1w-datasheet.pdf#page=5)

Use the current approved documents for an actual design or order. Unspecified contact travel, soldering details and acceptance limits require confirmation.

[Back to the guide index](../README.md)
