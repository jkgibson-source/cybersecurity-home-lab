# FR3Q Day 01 Lab Journal

**Date:** November 25, 2026<br>
**Session:** Commissioning and cross-platform validation<br>
**Receiver:** FR3Q (USB RTL-SDR-class receiver)<br>
**Primary hosts:** Jynx13 (stationary SDR workstation) and Luck13 (mobile USB-OTG host)<br>
**Applications exercised:** SDRmm and Mayhem<br>
**Session outcome:** Successful initial commissioning; 10 of 19 checklist objectives are now complete after documentation, one is partial, and eight remain.

## Evidence note

This journal separates three kinds of information:

- **Observed** — explicitly preserved in the conversation record.
- **Calculated** — derived from recorded measurements.
- **Procedure** — a command or step suitable for repeating the work.

The retained end-of-session record preserves the results and battery readings but not every byte of the earlier terminal transcript. Commands below are complete, runnable procedures for reproducing the work; they are not represented as a verbatim shell-history export. No screenshot files were attached to the retained conversation, so this journal links the relevant SDRmm reference screens instead of inventing screenshots.

## Executive summary

FR3Q progressed from newly opened hardware to a working receiver on both a stationary computer and a mobile USB-OTG host. The session established:

- successful cross-platform receiver operation;
- working SDRmm Patch and Rack configurations;
- broadcast and NOAA reception;
- aviation monitoring with two independent implementations;
- stable mobile USB-OTG reception with no reported thermal or stability problem;
- a preliminary Luck13 endurance estimate of about 4 hours 35 minutes from a full charge;
- partial, but not yet positive, 2-meter amateur-voice validation;
- a decision to keep aircraft tracking standalone and manually launched rather than integrate live aircraft data into BurrowMaster.

The receiver cost recorded in the session was **$47.95**.

## Hardware and topology

### Stationary configuration

```text
Antenna → FR3Q → USB host (Jynx13) → SDRmm
                                     ├─ Scope / waterfall
                                     ├─ analog channel → Speaker
                                     └─ ADS-B channel → Readout / Map / Decoder log
```

### Mobile configuration

```text
Antenna → FR3Q → USB-OTG adapter → Luck13 → Mayhem
```

The mobile chain does not depend on cellular service to receive local RF. NOAA, aircraft, and amateur-radio reception therefore remain useful when cellular connectivity is unavailable. Jynx13 remains the more capable stationary SDR workstation; Luck13 is the portable complement, not its replacement.

## Commissioning record

### 1. Physical and USB bring-up — completed

**Observed:** FR3Q operated on Jynx13 and later on Luck13 through USB OTG. The mobile session remained stable for 1 hour 17 minutes, with no reported disconnect, thermal fault, or application instability.

**Procedure — identify the receiver on Linux:**

```bash
lsusb
rtl_test -t
```

Expected healthy behavior is that `lsusb` lists the RTL2832-family device and `rtl_test -t` opens one device, identifies its tuner, and begins a sample test without repeated lost-sample or USB errors. Stop the continuous portion with `Ctrl-C`.

**Caveat:** Only one application can normally own FR3Q at a time. Stop SDRmm, Mayhem, `rtl_test`, `rtl_fm`, `readsb`, or another SDR program before starting a competing receiver path.

### 2. SDRmm installation and first receiver — completed

**Observed:** SDRmm was operational with FR3Q. Both Patch and Rack views were exercised.

**Procedure — diagnostic check:**

```bash
sdrmm --doctor
```

If the desktop application is used, it starts a private local server automatically. With the portable server, start it and browse to its printed address, normally `http://<redacted>:8080` locally.

**Patch configuration used as the reusable baseline:**

```text
Device iq  → Scope iq
Device iq  → channel iq
channel audio → Speaker audio          # analog modes
channel events → Readout events        # decoded state
channel events → Decoder log events    # retained events
channel events → Map events            # position-capable decoders
```

Set the Device sample rate to **2.4 MS/s** for the RTL-SDR baseline and for ADS-B. Tune the channel, not the Device; SDRmm moves the Device window to cover connected channels.

**Rack configuration:** select the controls needed for normal use and press `p` to pin them. Press `v` to switch between Patch and Rack. Changes save automatically in the active SDRmm workspace.

Reference screens:

- First receiver: <https://sdrmm.com/docs/start/first-receiver>
- Patch and Rack concepts: <https://sdrmm.com/docs/start/concepts>
- Workspaces and presets: <https://sdrmm.com/docs/start/workspaces>

### 3. Broadcast and weather reception — completed

**Observed:** Broadcast reception was established and FR3Q was left monitoring NOAA during the mobile endurance run. The 3:50 PM reading closed a sustained NOAA-monitoring interval.

**Procedure — direct NOAA audio test on Linux:**

```bash
rtl_fm -f 162.550M -M fm -s 48k -r 48k -g 28 -p 0 -E deemp - | aplay -r 48000 -f S16_LE -c 1
```

Adjust the frequency to the strongest local NOAA Weather Radio channel:

```text
162.400  162.425  162.450  162.475  162.500  162.525  162.550 MHz
```

Gain `28` and PPM `0` are starting values, not calibration results. Stop with `Ctrl-C`.

**SDRmm equivalent:** add an NFM channel at the selected NOAA frequency, connect `Device iq → NFM iq`, connect `NFM audio → Speaker audio`, open squelch far enough to hear the signal, and then set squelch just above the noise floor.

### 4. Aviation reception and tracking — completed

**Observed:** Two independent aviation-tracking implementations were made operational during Day 1. One path is the SDRmm ADS-B workspace; the second is the standalone `fr3q-air` path preserved in the operations runbook. The architecture decision is to launch aircraft tracking manually and keep it independent of BurrowMaster.

**SDRmm ADS-B patch:**

```text
Device (2.4 MS/s) iq → ADS-B (1090.000 MHz) iq
ADS-B events → Readout events
ADS-B events → Decoder log events
ADS-B events → Map events
Fixed/Phone position → ADS-B position      # optional but recommended
```

SDRmm documents ADS-B at 1090 MHz with a 2.4 MS/s device rate. Aircraft positions and events can be sent to Readout, Map, and Decoder log.

References:

- Aviation decoder notes: <https://sdrmm.com/docs/operate/decoders/aviation-marine>
- Displays and logs: <https://sdrmm.com/docs/operate/displays>
- Decoder catalog: <https://sdrmm.com/docs/operate/decoders>

### 5. Two-meter amateur voice — partially completed

**Observed:** The 2-meter band was explored and squelch behavior was tested, but no amateur voice transmission was positively identified. This remains the sole partial checklist objective.

**Procedure:** use NFM, begin near a known local repeater output or a national calling frequency appropriate to the operating region, and keep the bandwidth narrow. For the US simplex calling frequency:

```bash
rtl_fm -f 146.520M -M fm -s 48k -r 48k -g 28 -p 0 -l 20 - | aplay -r 48000 -f S16_LE -c 1
```

The squelch value `20` is only a starting point. A silent test is not a receiver failure; 2-meter activity can be intermittent. Positive completion requires intelligible amateur voice or an identified repeater transmission.

## Antenna measurements

The following are **per-side telescopic dipole lengths** calculated as a free-space quarter wavelength. For a center-fed dipole, extend **each arm** to the listed length. Real installations may need trimming because the feed line, element diameter, angle, nearby metal, and mounting surface change resonance.

Formulae:

```text
each arm, inches ≈ 2808 / frequency_MHz
each arm, cm     ≈ 7132 / frequency_MHz
tip-to-tip dipole ≈ 2 × each-arm length
```

| Use | Center frequency | Each arm | Tip to tip |
|---|---:|---:|---:|
| Broadcast FM reference | 100.000 MHz | 28.08 in / 71.32 cm | 56.16 in / 142.64 cm |
| Civil airband reference | 125.000 MHz | 22.46 in / 57.06 cm | 44.93 in / 114.11 cm |
| 2 m simplex calling | 146.520 MHz | 19.16 in / 48.68 cm | 38.33 in / 97.35 cm |
| NOAA weather | 162.550 MHz | 17.27 in / 43.88 cm | 34.55 in / 87.75 cm |
| UAT aircraft | 978.000 MHz | 2.87 in / 7.29 cm | 5.74 in / 14.58 cm |
| ADS-B / Mode S | 1090.000 MHz | 2.58 in / 6.54 cm | 5.15 in / 13.09 cm |

For vertically polarized land-mobile, weather, and airband signals, place the dipole elements in a vertical line where practical. For 1090 MHz, a short element or purpose-built ADS-B antenna will usually be less awkward and more repeatable than a long telescopic pair collapsed to its minimum.

## Mobile endurance test 001

**Date:** November 25, 2026<br>
**Chain:** Luck13 + FR3Q + Mayhem<br>
**Total measured runtime:** 1 hour 17 minutes<br>
**Battery consumed:** 28 percentage points<br>
**Average drain:** 21.8 percentage points per hour<br>
**Linear full-charge projection:** approximately 4 hours 35 minutes

| Time | Battery remaining | Interval change | Notes |
|---|---:|---:|---|
| 2:33 PM | 70% | baseline | Test baseline |
| 2:39 PM | 68% | -2 points | Early check |
| 3:13 PM | 56% | -12 points | Continued operation |
| 3:50 PM | 42% | -14 points | Final reading; NOAA monitoring interval completed |

Calculation:

```text
elapsed = 77 minutes = 1.2833 hours
drain rate = 28 / 1.2833 = 21.8 percentage points/hour
projected runtime = 100 / 21.8 = 4.59 hours ≈ 4 h 35 min
```

### Battery caveats

- This is a **projection**, not a measured 100%-to-shutdown result.
- Battery gauges are not laboratory instruments and discharge is not perfectly linear.
- Screen brightness, CPU load, audio volume, USB voltage conversion, temperature, and decoder workload can change consumption.
- The useful planning assumption is **up to about four hours**, leaving reserve rather than planning around the 4 h 35 min extrapolation.
- No powered hub or extra battery purchase is justified by the current normal mission profile. A charge-passthrough OTG hub is only a future option for unusually long sessions.
- In an emergency, generator capacity is expected to be reserved for more essential loads; portable RF use should therefore be planned around Luck13's own stored energy.

## Commands and repeatable checks

### Receiver ownership check

```bash
pgrep -af 'sdrmm|rtl_|readsb|dump1090'
```

### Short raw-IQ capture — not yet performed

This command is deliberately recorded as the next experiment, not a completed result:

```bash
mkdir -p "$HOME/SDR/FR3Q/captures"
rtl_sdr -f 162550000 -s 2400000 -g 28 -n 24000000 \
  "$HOME/SDR/FR3Q/captures/noaa-162550-10s-cu8.iq"
```

At 2.4 MS/s and unsigned 8-bit I/Q, 24,000,000 complex samples produce roughly 48 MB for ten seconds. Record frequency, sample rate, gain, PPM, antenna, and UTC time beside every capture. IQ capture remains outstanding and does not affect the completed count in this document.

### File verification after a future capture

```bash
ls -lh "$HOME/SDR/FR3Q/captures/noaa-162550-10s-cu8.iq"
shasum -a 256 "$HOME/SDR/FR3Q/captures/noaa-162550-10s-cu8.iq"
```

## Screenshots and visual references

No original screenshot file was attached to the retained session. Appropriate screenshots for a future journal revision are:

1. SDRmm Patch showing Device, channel, Scope, and output wiring.
2. SDRmm Rack showing the pinned daily controls.
3. ADS-B Map or Readout with aircraft visible; obscure precise home position before sharing.
4. Luck13 battery screen at the beginning and end of a controlled endurance run.
5. Mayhem receiver screen showing the tuned NOAA or aviation frequency.

Until those are captured, the official SDRmm pages linked above are the visual references.

## Decisions

### Standalone/manual aviation operation

Aircraft tracking will remain a standalone, manually started capability. It will **not** be embedded in BurrowMaster and BurrowMaster will not automatically start it. Reasons:

- prevents an SDR process from unexpectedly claiming FR3Q;
- avoids exposing live aircraft or station-location data to an unrelated service;
- reduces background power draw and complexity;
- keeps failure and troubleshooting boundaries clear;
- matches the occasional-use mission profile.

### Mobile power

Do not buy a powered hub or additional battery hardware solely on the basis of Day 1. Normal simultaneous Luck13 + FR3Q use is expected to remain under four hours. Revisit only if later measured sessions routinely exceed that window.

## Outstanding work after documentation

1. Positively identify a 2-meter amateur voice transmission (partial objective).
2. Make and verify a short, documented IQ capture.
3. Measure a full-charge mobile endurance curve with controlled settings.
4. Perform a controlled thermal and stability soak.
5. Calibrate and record FR3Q's PPM correction.
6. Compare antenna lengths/orientations and record signal metrics.
7. Run a longer ADS-B range/aircraft-count test.
8. Validate one additional decoder or receive class selected for the next session.
9. Capture the recommended screenshots and attach them to a future journal revision.

The formal 19-item checklist counts IQ capture as outstanding and documentation as completed; screenshot collection is a documentation enhancement, not a twentieth commissioning objective.
