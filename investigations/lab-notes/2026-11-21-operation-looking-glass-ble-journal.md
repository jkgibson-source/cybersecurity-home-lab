# Operation Looking Glass — Luma <redacted>

## BLE investigation lab journal and next-session runbook

**Report compiled:** 2026-11-21<br>
**Target:** Luma smart glasses, advertised as `<redacted>`<br>
**Investigation host:** Jynx13 running DragonOS<br>
**Scope:** Bluetooth Low Energy discovery, device identification, protocol leads, and GPS/GNSS feasibility

---

## 1. Purpose

This entry records what has already been observed so the next session can begin from evidence instead of repeating broad discovery work. It also separates confirmed observations from working hypotheses and third-party reverse-engineering claims.

The immediate next objective is a clean, logged BLE connection and GATT service discovery. A second objective is to determine whether skating-route tracking can be supported by SS_13's phone location services. There is currently no evidence that Luma contains an onboard GPS/GNSS receiver.

The earlier YOLO idea is out of scope. Luma already provides useful object recognition and descriptive output, so a separate YOLO project would duplicate working functionality without helping the present BLE or location questions.

---

## 2. Verified device identity

### 2.1 EYEVUE screenshot

The following identifiers were visible in the EYEVUE device-information screenshot and are treated as verified for this unit:

| Field | Verified value | Note |
|---|---:|---|
| Device name | `<redacted>` | Matches the BLE scan-response name. |
| Device type | `TK11Y303` | Most useful hardware-family search identifier found so far. |
| Hardware version | `V2` | App-reported hardware revision. |
| Bluetooth Version | `V2.0.3` | EYEVUE's label; do **not** assume this means Bluetooth Core Specification 2.0. It is more likely a device Bluetooth firmware/software version. |
| ISP Version | `V2.3.9` | App-reported imaging/ISP version. |
| MAC address | `<redacted>` | Matches the address associated with the BLE investigation target. |

### 2.2 Jynx13 Bluetooth controller

The DragonOS host controller was identified as:

- Interface: `hci0`
- Controller vendor/family: Broadcom
- Controller address: `<redacted>`
- BlueZ version: `5.85`

This address belongs to Jynx13's Bluetooth controller, not to Luma.

---

## 3. Verified BLE observations

The following was observed during scanning/capture on Jynx13:

- Luma emitted connectable `ADV_IND` advertising packets.
- A corresponding `SCAN_RSP` exposed the local name `<redacted>`.
- Manufacturer data was decoded with company identifier **1494**, assigned to **Zhuhai Jieli Technology Co., Ltd.**
- The device address under investigation was `<redacted>`, consistent with the EYEVUE screenshot.
- RSSI readings were present in the scan/capture output. The surviving notes do not preserve a trustworthy numeric value or range, so none is invented here. The saved captures should be used to recover exact readings if needed.
- Two packet captures were created:
  - `luma-startup.btsnoop`
  - `luma-startup-02.btsnoop`

These observations establish that Luma was advertising over BLE and was discoverable by Jynx13. A connectable advertisement means the peripheral advertised itself as accepting a connection; it does not prove that a connection or GATT session was successfully established.

---

## 4. Connection attempts and session-quality note

Attempts to connect from Jynx13 were **unsuccessful or not conclusively confirmed**. The available record does not justify claiming a completed BLE connection, service discovery, pairing, or characteristic access.

One session also suffered from a mixed-terminal/replay problem: captured output and commands became interleaved or were replayed in the wrong terminal context. That makes ambiguous lines unsuitable as proof of connection state. Future sessions should keep packet capture and interactive control in separate terminals, log both, and never paste `btmon` output back into a shell or `bluetoothctl` prompt.

Current stopping point:

1. Advertising identity is confirmed.
2. BLE connection remains unconfirmed.
3. Luma's GATT services and characteristics have not yet been verified directly on this unit.
4. No protocol command has yet been verified directly against this unit.

---

## 5. External reverse-engineering lead — not yet verified on Luma

The strongest external lead is:

[Eyevue Smart Glasses (E09) — BLE Protocol & AI Assistant Developer Reference](https://github.com/sctg-development/ai-smart-glasses-e09/blob/main/REVERSE_ENGINEERING_EYEVUE_BLE_PROTOCOL.md)

That document describes E09-family hardware and an EYEVUE reference app. It reports a custom BLE control service and commands that could provide concrete targets after Jynx13 obtains a real GATT connection:

| Claimed item | Claimed purpose | Status on this `TK11Y303` / hardware `V2` unit |
|---|---|---|
| Service `0xAA12` | Primary custom BLE service | **Unverified** |
| Characteristic `0xAA13` | Command write | **Unverified** |
| Characteristic `0xAA14` | Command response/notification | **Unverified** |
| Command `0x55` | Device/firmware information query and response | **Unverified** |
| Command `0x95` | Hardware-capability bitmask (`GET_SUPPORT_FUNCTION`) | **Unverified** |

The reference also discusses `0xAA15` for photo/file-transfer notifications and the standard Battery Service `0x180F`, but neither has been verified on the user's unit.

The reference warns that behavior may differ across hardware, firmware, app, provisioning, and cloud revisions. Its results are a test plan, not proof about Luma. In particular, do not send writes merely because a UUID or command is documented elsewhere. First confirm the service table, preserve a capture, and begin with read-only discovery.

### Useful protocol implications if compatibility is later confirmed

- `0x55` may allow direct comparison between bytes reported over BLE and the versions shown by EYEVUE.
- `0x95` is described as a feature-capability bitmask. The documented flags do not include GPS/GNSS.
- The external reference describes phone/cloud-assisted AI behavior and says a phone-side AI session can include latitude and longitude. That is evidence of phone location use in the app architecture, not evidence of a GPS receiver in the glasses and not evidence of route recording.

---

## 6. GPS/GNSS and skating-route tracking

### Verified facts

- No onboard GPS or GNSS hardware has been identified.
- No GPS/GNSS service, characteristic, command, or sensor output has been observed from Luma.
- The external E09 protocol reference does not document an onboard GPS/GNSS command.
- Its described `0x95` capability bits do not include GPS/GNSS.

### Hypotheses to test

1. **Most plausible:** SS_13 records the skating route using its own location services while Luma remains connected for its normal features.
2. **Possible:** EYEVUE reads SS_13's location and sends individual coordinates to its cloud service for contextual AI functions. This does not necessarily mean the app records a route.
3. **Unproven and currently unsupported:** Luma contains an onboard GPS/GNSS receiver and exposes location through BLE, Wi-Fi, metadata, or another channel.

### Practical recommendation

For actual skating-route recording, begin with a known phone-based route tracker on SS_13. It can provide route, distance, elapsed time, pace/speed, and timestamps without depending on undocumented glasses behavior. Separately inspect EYEVUE's location permission and behavior to learn whether it uses phone coordinates. Treat that as a privacy and architecture investigation, not as the primary route-recording solution.

---

## 7. Evidence classification

### Verified locally

- Screenshot identifiers: `TK11Y303`, hardware `V2`, Bluetooth Version label `V2.0.3`, ISP `V2.3.9`, MAC `<redacted>`.
- Jynx13: DragonOS, BlueZ `5.85`, Broadcom `hci0`, controller address `<redacted>`.
- Connectable `ADV_IND` packets and a `SCAN_RSP` containing `<redacted>`.
- Manufacturer identifier 1494 decoded as Zhuhai Jieli.
- RSSI fields were observed, although an exact value was not preserved in the notes.
- Capture filenames `luma-startup.btsnoop` and `luma-startup-02.btsnoop`.

### Unresolved hypotheses

- Luma may implement some or all of the externally documented E09 BLE protocol.
- EYEVUE may use SS_13's location for AI context or other functions.
- Phone-assisted route recording may coexist with Luma's normal Bluetooth connections.
- Onboard GPS/GNSS remains possible in the abstract but is unsupported by current evidence.

### External leads only

- Custom service/characteristics `AA12` / `AA13` / `AA14`.
- Device-information command `0x55`.
- Capability command `0x95`.
- Standard Battery Service `0x180F` and file-transfer characteristic `AA15`.
- Phone-side AI session fields that can include latitude/longitude.

---

## 8. Clean next-session runbook

### Rules for the session

- Use one command at a time.
- Use two terminals: **Capture** and **Control**.
- Log both terminals from the beginning.
- Keep SS_13/EYEVUE disconnected from Luma during the Linux connection attempt so there is no competing central connection. Restore normal pairing afterward.
- Do not run broad automation, brute-force writes, firmware operations, factory reset, or exploratory command floods.
- Do not start a YOLO project.
- Stop after the first clearly documented new result. Review the logs before escalating.

The commands below assume a new folder in the current user's home directory. Replace `YYYY-MM-DD` with the actual session date.

### A. Capture terminal

Create a session directory:

```bash
mkdir -p ~/operation-looking-glass/luma-<redacted>/YYYY-MM-DD
```

Enter it:

```bash
cd ~/operation-looking-glass/luma-<redacted>/YYYY-MM-DD
```

Start a terminal transcript:

```bash
script -a capture-terminal.log
```

Start a fresh Bluetooth packet capture:

```bash
sudo btmon -w luma-next-session.btsnoop
```

Leave this terminal alone while testing. When finished, press `Ctrl+C`, then run `exit` once to close the transcript.

### B. Control terminal

Enter the same session directory:

```bash
cd ~/operation-looking-glass/luma-<redacted>/YYYY-MM-DD
```

Start a separate transcript:

```bash
script -a control-terminal.log
```

Record the local controller state:

```bash
bluetoothctl show
```

Open the Bluetooth control prompt:

```bash
bluetoothctl
```

At the `bluetoothctl` prompt, issue each line separately and wait for its result:

```text
power on
```

```text
scan on
```

Wait until `<redacted>` appears. Record several RSSI updates if shown, then stop scanning:

```text
scan off
```

Inspect the known address:

```text
info <redacted>
```

Make one connection attempt:

```text
connect <redacted>
```

Immediately inspect state again:

```text
info <redacted>
```

Only if the output explicitly says `Connected: yes`, enter the GATT menu:

```text
menu gatt
```

Then request a read-only attribute listing:

```text
list-attributes
```

Do not write to any characteristic in this session. Save the service/characteristic listing first and check whether `AA12`, `AA13`, `AA14`, `AA15`, or `180F` is actually present.

Leave `bluetoothctl`:

```text
quit
```

Close the terminal transcript:

```bash
exit
```

### C. End-of-session checklist

- Confirm the new `.btsnoop` file is non-empty.
- Preserve `capture-terminal.log` and `control-terminal.log` beside it.
- Record whether `Connected: yes` ever appeared; do not infer connection from advertising alone.
- If connected, record the exact GATT UUIDs before attempting any protocol command.
- Extract and note the RSSI values or range from the new log/capture.
- Keep the two earlier captures unchanged as baseline evidence.
- Add a short journal entry stating what changed and what remains unknown.

---

## 9. Next decision gate

Proceed to protocol testing only after a repeatable connection and service discovery are captured. If Luma exposes the externally claimed custom service, the safest first protocol target is a read-only/device-information workflow such as the claimed `0x55`, followed by the claimed `0x95` capability query. The exact frame format and notification setup must be reviewed before sending either command, and all traffic should be captured.

If the custom UUIDs are absent, stop and reassess rather than assuming the reference applies. The hardware identifier `TK11Y303`, version set, and captures should then become the basis for a more targeted investigation.

---

## 10. Concise conclusion

Luma is positively identified as `<redacted>`, device type `TK11Y303`, hardware `V2`, at `<redacted>`. Jynx13 reliably observed connectable BLE advertising, the device name, manufacturer identifier, and RSSI fields, and produced two `.btsnoop` captures. A successful BLE connection and Luma's GATT table have not yet been proven.

The public E09 reverse-engineering document provides strong, testable leads—especially `AA12`/`AA13`/`AA14`, `0x55`, and `0x95`—but none is yet verified on this hardware. GPS/GNSS remains unknown, with no evidence of an onboard receiver. For skating routes, SS_13 phone-assisted tracking is the practical path while EYEVUE's use of phone location is investigated separately.
