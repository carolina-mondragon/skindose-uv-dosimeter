# SkinDose — Skin-Mounted UV Dosimeter

**Design project · EEE 4393C Wearable Electronics · Florida International University · Fall 2026**
Carolina Mondragon

> Status: design and technical proposal (not yet fabricated). Prototype development is planned as a follow-up capstone project.

## Problem

Skin cancer is the most common cancer in the US, and most melanoma cases are linked to UV exposure. People get sunburned because UV is invisible, they apply far less sunscreen than the label assumes (so an SPF 50 can perform like SPF 3–12), sunscreen wears off with sweat and swimming, and weather apps only give a city-wide UV forecast.

## Concept

SkinDose is a flexible adhesive patch (~30 mm wide, 2–4 mm thick) worn on sun-exposed skin, such as the back of the wrist. It has two sensing windows:

- **Window A (bare):** measures ambient UV.
- **Window B (sunscreen pad):** the user applies sunscreen on a textured pad, and the sensor measures the UV that gets through it.

Once per second the patch compares the user's accumulated UV dose with their personal burn threshold and buzzes when they should **reapply sunscreen** or **seek shade**.

| Solution | What it measures | Limitation |
|---|---|---|
| UV index apps | City-level UV forecast | Not personal; ignores shade, posture and sunscreen |
| Photochromic UV bands | Color change with UV dose | Single-use and qualitative |
| My Skin Track UV | UVA dose; battery-free NFC clip | Worn on clothing; no live alert; blind to sunscreen |
| Heo et al. dosimeter | UVA/UVB/blue dose; mm-scale | Ambient light only; no protection estimate |
| **SkinDose** | Ambient and through-sunscreen UV, live | Measures effective SPF and personal dose |

## Technical approach

- **Sensing:** four 4H-SiC photodiodes (UVA 315–400 nm and UVB 280–315 nm, one pair under each window). The 3.26 eV bandgap gives a ~380 nm cutoff, so no visible-light filter is needed. They run in photovoltaic mode at zero bias.
- **Electronics:** charge integrator + ADC → nRF52832 BLE microcontroller, plus an accelerometer (posture and covered-patch detection) and a piezo haptic actuator.
- **UV index:** irradiance from E = I / (R·A) with R ≈ 0.1 A/W and A = 1 mm², weighted by the CIE erythema action spectrum.
- **Effective SPF:** Beer-Lambert transmission ratio between the two windows, valid up to about SPF 100. The value is compared with a sweat/water decay model, and the lower of the two is used.
- **Sampling:** for skin type I at UVI 12, 1 MED is reached in about 11 minutes, so keeping the error under 1% of MED needs a sample at least every 6.7 s. The patch samples at 1 Hz to handle clouds, shade and movement.
- **Alerts:** "seek shade" at 80% of the user's MED; "reapply" when effective SPF drops below half its starting value. If the patch is covered, it falls back to the last reading or the phone's local UV index, whichever is higher (0.3% error in a simulated Miami beach day with 45 minutes covered).
- **Personal skin type:** Fitzpatrick I–VI from a short quiz, a forearm photo next to a white sheet (Individual Typology Angle), and a nightly "Did you burn today?" check that refines the personal MED over time.

## Power and form factor

| Task | Rate | Average current |
|---|---|---|
| MCU sleep with RTC | continuous | 2 µA |
| Wake, read sensors, add dose | 1 Hz | 6 µA |
| SiC photodiodes (zero bias) | continuous | ≈ 0 µA |
| BLE updates to phone | every 1–5 min | ≈ 5 µA |
| Piezo haptic alerts | ~10 per day | ≈ 3.5 µA |
| **Total (with margin)** | | **≈ 20 µA** |

- ~1,500 h (about 2 months) on a 30 mAh flexible Li-Po, recharged wirelessly through an inductive coil in about 2 hours. An optional 1 cm² flexible solar cell could supply more than 100× the average load in sunlight.
- Polyimide flex PCB with copper serpentine interconnects, with rigid parts kept on the neutral plane. Encapsulated in Sylgard 184 silicone and attached with a replaceable medical adhesive.

## Build, test and validation plan

1. **Bench prototype:** calibrate the photodiodes, integrator and BLE board against a spectroradiometer (target ±10% UV index).
2. **Sunscreen validation:** check SPF 30/50 on the pad against in-vitro SPF methods (ISO 23675), and test resistance to water, sweat and rubbing.
3. **Flexible prototype:** 10,000 bending cycles; IP67 sealing.
4. **Field study:** participants in Miami wear SkinDose alongside reference dosimeters; personal MED and quiz results are compared with dermatologist assessment.

## Regulatory and ethical considerations

- Positioned as an FDA **general wellness** device (sun-safety education, not diagnosis).
- Relevant standards: ISO 10993-1 (biocompatibility), IEC 60601-1-11 (home-use medical electrical equipment), IEC 62133-2 (batteries), FCC Part 15 (radio).
- The algorithm and quiz must be validated across all six skin types.
- Data stays on the phone. Sharing with a dermatologist is optional, and there is no data selling or advertising. The app is bilingual (English/Spanish) for Miami users.

## Files

- `SkinDose_Final_Report.pdf`: full report with figures, simulations and references.
