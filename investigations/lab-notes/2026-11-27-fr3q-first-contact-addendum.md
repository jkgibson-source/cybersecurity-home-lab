# FR3Q First Contact — Day 01 Lab Journal Addendum

**Date:** November 27, 2026<br>
**Baseline amended:** `FR3Q-Day-01-Lab-Journal.md` dated November 25, 2026<br>
**Receiver:** FR3Q (USB RTL-SDR-class receiver)<br>
**Host:** Jynx13<br>
**Application:** SDR++<br>
**Frequency:** 147.150000 MHz, as encoded in all four recording filenames<br>
**Event:** Flamingo Net<br>
**Outcome:** First positively identified reception of intelligible 2-meter amateur voice; commissioning Objective #11 completed.

## Scope and evidence discipline

This addendum records only details preserved in the retained conversation, filenames, measured durations, and the November 25 baseline. It does not rewrite the Day 01 journal.

- **Verified:** exact filename, encoded frequency/start time/date, and measured duration supplied by the operator.
- **Reported:** successful Flamingo Net reception, multiple audible callsign check-ins, intelligible amateur voice, SDR++ recording, and use of FR3Q on Jynx13.
- **Not verified from the retained evidence:** exact antenna element length/orientation, SDR++ gain, filter bandwidth, squelch value, PPM correction, software version, and recording sample format. These are intentionally not invented.

## First-contact result

The November 25 session left Objective #11 partially complete because the 2-meter band and squelch had been explored without positively identifying amateur voice. On November 27, the operator received the Flamingo Net on 147.150 MHz, heard multiple callsign check-ins, and preserved demodulated audio recordings. This supplies the identified event, frequency, date/time, and intelligible voice evidence required to close the objective.

The current record treats the reception as narrowband FM amateur voice. The exact SDR++ mode label and filter settings were not preserved separately, so no more specific configuration is claimed.

## Recording inventory

Durations below are reproduced exactly as measured. Human-readable values are calculated without rounding away the source measurement.

| Recording filename | Encoded local start | Exact duration (s) | Human-readable duration | Classification |
|---|---:|---:|---:|---|
| `audio_147150000Hz_19-45-40_27-11-2026.wav` | 19:45:40 | 434.733104 | 7:14.733104 | Extended first net recording |
| `audio_147150000Hz_19-53-51_27-11-2026.wav` | 19:53:51 | 1.800750 | 0:01.800750 | Accidental quick clip caused by a double-click |
| `audio_147150000Hz_19-53-54_27-11-2026.wav` | 19:53:54 | 155.283708 | 2:35.283708 | Second recording |
| `audio_147150000Hz_19-56-38_27-11-2026.wav` | 19:56:38 | 30.583271 | 0:30.583271 | Final recording |

**Total duration, all four WAV files:** 622.400833 seconds (**10:22.400833**).<br>
**Total excluding the 1.800750-second accidental clip:** 620.600083 seconds (**10:20.600083**).

These are demodulated audio WAV files, not raw IQ captures. They do **not** complete Objective #12.

## Configuration record

### Verified or reported for this session

```text
2-meter signal → antenna → FR3Q → Jynx13 → SDR++ → demodulated WAV audio
center frequency: 147.150000 MHz
event: Flamingo Net
recording directory reported by the operator:
/home/<redacted>/.config/sdrpp/recordings/
```

### Baseline guidance, not proof of the November 27 setup

The November 25 runbook recommends a vertically oriented center-fed telescopic dipole for 2-meter land-mobile signals and gives **19.16 in / 48.68 cm per arm** at 146.520 MHz. That recommendation does not establish what was physically used on November 27, and it should not be backfilled as an observation.

## Confirmed achievements

- First confirmed reception of amateur radio voice traffic with FR3Q.
- First successful reception of a scheduled amateur radio net.
- Multiple audible callsign check-ins.
- Successful SDR++ demodulated-audio recording.
- Recording persistence confirmed by locating all four WAV files in the SDR++ recording directory.
- Exact duration measurement completed for all four recordings.
- Commissioning Objective #11 moved from partial to completed.

## What remains open

- Objective #12: capture and verify a raw IQ sample.
- Record antenna dimensions, orientation, location, cable arrangement, gain, mode, bandwidth, squelch, PPM, and SDR++ version during the next comparable session.
- Preserve checksums for historically important recordings.
- Attach screenshots as dated visual evidence only after sensitive station-location details are obscured.
- Improve reception quality through controlled antenna, gain, bandwidth, squelch, and placement tests; the November 27 result proves reception, not optimization.

## Checklist effect

```text
November 25 baseline: 10 completed + 1 partial + 8 outstanding = 19
November 27 update:   11 completed + 0 partial + 8 outstanding = 19
Progress:             11/19 = 57.9%
```
