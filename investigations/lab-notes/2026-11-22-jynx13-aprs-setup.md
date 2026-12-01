# The Burrow Lab Journal — Jynx13 APRS simulation

**22 November 2026 · Jynx13 · DragonOS · Dire Wolf 1.8.1 (`1.8.1+dfsg-2`)**

The lab used synthetic 1200-baud AX.25/APRS audio to exercise Dire Wolf, then fed the same position test through a temporary PipeWire route. The launcher reproduced the decode and cleaned up after Ctrl+C. The RTL-SDR and SDR++ receive path remain to be tested.

## 1. Recover a sample configuration and establish the decoder settings

The Dire Wolf package carries the Linux sample as `usr/share/doc/direwolf/conf/direwolf.conf.gz`. Jynx13 retains `~/direwolf_1.8.1+dfsg-2_amd64.deb`. The following recovery method was verified by reading the sample from that archive and works even when the installed documentation copy is missing. It writes a separate reference file and preserves the active config.

```bash
dpkg-deb --fsys-tarfile ~/direwolf_1.8.1+dfsg-2_amd64.deb |
  tar -xOf - ./usr/share/doc/direwolf/conf/direwolf.conf.gz |
  gzip -dc > ~/direwolf.sample.conf
```

The saved active file, `~/direwolf.conf`, selects stdin for input and a null output (`ADEVICE stdin null`). Channel 0 uses the placeholder callsign `N0CALL` and `MODEM 1200`. The configuration is for local decoding, with no IGate, beacon, or PTT configured. A companion runbook file was referenced in the original notes but was not included with these attachments.

## 2. Prove the decoder with clean generated packets

The saved WAVs are mono, 16-bit PCM at 44.1 kHz. The 1200-baud modem uses 1200 Hz mark and 2200 Hz space. The built-in test checks basic AX.25 demodulation. The custom position frame adds a check that the full Dire Wolf process recognizes and interprets APRS position data.

| Saved fixture | Offline result |
| --- | --- |
| `~/burrow-aprs-test.wav` | 4 of 4 clean frames from `WB2OSZ-15>TEST`, numbered 1 through 4 |
| `~/burrow-aprs-position.wav` | 1 of 1 from `N0CALL>APDW18`, with the comment `The Burrow APRS test` |

```bash
atest ~/burrow-aprs-test.wav
atest ~/burrow-aprs-position.wav
```

For recreating equivalent fixtures with the installed `gen_packets`, use these commands in a scratch directory.

```bash
gen_packets -o burrow-aprs-test.wav
printf '%s\n' 'N0CALL>APDW18:!<redacted>-The Burrow APRS test' |
  gen_packets -o burrow-aprs-position.wav -
gen_packets -n 100 -o burrow-aprs-noise.wav
```

## 3. Measure recovery on the noisy fixture

The 100-frame synthetic noise test compares the bit-repair settings against the same audio. These counts were reproduced from the saved file on Jynx13.

| Setting | CRC handling | Decoded |
| --- | --- | ---: |
| `-F 0` | Accept frames that already pass CRC | 72/100 (72%) |
| `-F 1` | Try single-bit repair on frames with a bad CRC | 77/100 (77%) |
| `-F 2` | Try a higher level of bit repair | 77/100 (77%) |

```bash
for mode in 0 1 2; do
  atest -F "$mode" ~/burrow-aprs-noise.wav
done
```

F1 recovered five additional frames, a gain of five percentage points. F2 added zero on this fixture. These are offline measurements on generated audio. The saved receiver config contains no bit-repair override.

## 4. Build the PipeWire path manually

The lab progressed from direct file decoding to playback through a virtual sink. `Burrow-APRS` is the display name and `burrow-aprs` is the node name.

```text
Position WAV → pw-play → burrow-aprs sink → monitor_FL
             → pw-record input_MONO → raw PCM FIFO → Dire Wolf stdin
```

`pw-loopback` provides the temporary sink. `pw-record --target 0` disables automatic target selection, so the monitor can be linked explicitly without picking up the default microphone. The recorder writes one channel of signed 16-bit raw PCM at 44,100 samples per second. The FIFO carries PCM bytes with no WAV header. The earlier manual route decoded the position packet, as reported in the chat before the launcher replay.

## 5. Automate startup and fix the recorder port

The launcher creates a temporary directory and FIFO, starts `pw-loopback`, `pw-record`, and Dire Wolf, and waits for the PipeWire ports before linking. It tracks all three child process IDs for cleanup.

The first launcher assumed a stereo recorder input. The actual recorder was mono because it used `--channels 1`. The applied patch changed both uses of `pw-record:input_FL` to `pw-record:input_MONO` and removed the optional `input_FR` link. The final link takes `burrow-aprs:monitor_FL` into the mono input. Use `pw-link -o` and `pw-link -i` to inspect output and input names if the port wait fails. A unique recorder name was discussed as a future improvement. The tested launcher still uses `pw-record`.

## 6. Verify the launcher end to end

The corrected launcher reported KISS TCP on 8001 and AGW on 8000, then printed `Virtual audio routing connected` and `Ready for APRS audio`. In a second terminal, the test was replayed with:

```bash
pw-play --target burrow-aprs ~/burrow-aprs-position.wav
```

The launcher terminal showed:

```text
N0CALL audio level = 50(14/14)    |||||_|__
[0.2] N0CALL>APDW18:!<redacted>-The Burrow APRS test<0x0a>
Position, House, WB2OSZ DireWolf
<redacted>
The Burrow APRS test
```

This confirmed the full software route from playback to APRS position interpretation. `<0x0a>` is the printed representation of the trailing line-feed byte in the test payload.

## 7. Stop and verify cleanup

After Ctrl+C the user ran:

```bash
pw-link -o | grep -i burrow; pgrep -af 'pw-loopback|pw-record|direwolf'
```

The command returned straight to the prompt with no output. The check found no matching Burrow output ports or decoder, recorder, or loopback processes. The saved script and configuration persist across logins. Each launch reconstructs the PipeWire route and FIFO. The available record contains a successful start, test, and stop, with no separate post-reboot test recorded.

## 8. Next lab — SDR++ and RTL-SDR

The next step is to receive RF with the RTL-SDR, select the local APRS channel in SDR++, demodulate it in narrow FM, and direct the audio output to `Burrow-APRS`. Run the WAV smoke test first so the software route has a known-good baseline, then look for packets from received RF. Tuner setup, SDR++ audio selection and levels, and live packet reception are pending.

## Source notes

The available Learning Ham Radio chat (`<redacted>`) contains the final patch, startup, decode, and shutdown. Earlier turns were unavailable. The earlier lab stages were reconstructed from the package, saved WAVs, working files, and the chat’s recap. The recovery and fixture-generation commands document how to reproduce those stages. Their exact original command lines are unverified.
