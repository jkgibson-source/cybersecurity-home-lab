# OpenSet-LLM K1t3 Lab Journal

**Experiment date:** November 29, 2026<br>
**Host OS:** Fedora 45<br>
**Purpose:** Preserve the installation, troubleshooting, performance, thermal, and output-quality observations from an exploratory OpenSet-LLM session on an AVX2-only Haswell laptop.

## Evidence policy and source limitations

This journal separates sources as follows:

- **Server log:** text emitted by the OpenSet-LLM server, including token counts, timing, and speculative-decoding acceptance.
- **Screenshot:** a value visibly displayed in an attached browser or health-dashboard screenshot.
- **User-reported observation:** a measurement or fact stated in the conversation or detailed handoff, but not present in the accessible server-log excerpt.
- **Derived:** arithmetic performed from observed values.

Revised against the complete visible conversation, including original installation terminal output, screenshots and server-log excerpts. Full raw logs and independently verified historical thermal incident are not available.

## Test system and build record

| Item | Recorded value | Source |
|---|---:|---|
| CPU | Intel Core i7-4770HQ, 4 cores / 8 threads | Detailed handoff |
| CPU instruction set used for compatibility assessment | AVX2, FMA, F16C | Detailed handoff |
| RAM | 15,883 MiB | Detailed handoff |
| Operating system | Fedora 45 | Detailed handoff |
| OpenSet-LLM repository commit | `d47281c` | Detailed handoff |
| PrismML fork commit | `e3de715` | Detailed handoff |
| Build | Native build with 10 patches | Detailed handoff |
| Model file size | 6,212,666,656 bytes | Detailed handoff; independently repeated in the accessible server-log excerpt |
| Installed footprint | 7.5G | Detailed handoff |
| Context | 4,096 tokens | Detailed handoff |
| Startup mode | Manual | Detailed handoff |
| Listener | Loopback `<redacted>:8088` | Detailed handoff and recorded launch commands |

The original port `8080` was already in use. The conflict was resolved by moving the manually started server to loopback port `8088`.

## Chronological record

### Installation record (recovered from the original conversation)

Repository: https://github.com/opensetlabs/openset-llm ; checkout `d47281c` (installer rejects non-GGUF download changelog). Pinned engine: `e3de715222b2667c54a267441159a5729f11155e` from PrismML-Eng/llama.cpp. Fedora 45, x86_64, Haswell i7-4770HQ 2.20 GHz / 3.40 GHz maximum, 4 physical cores and 8 logical CPUs, AVX2/FMA/F16C, no AVX-512, 6 MiB L3 and 128 MiB L4. Initial memory: 15 GiB usable, 8.6 GiB available; swap 2.1 GiB used of 8 GiB. Home filesystem: 232G total, 182G used, 47G available. No new system packages were necessary.

```bash
mkdir -p ~/Research
cd ~/Research
git clone https://github.com/opensetlabs/openset-llm.git
cd openset-llm
git log -1 --oneline
ls -lah
cat /etc/os-release
./install.sh --check
for cmd in git curl python3 cmake gcc g++ ninja; do
    if command -v "$cmd" >/dev/null 2>&1; then
        printf '[OK] %s\n' "$cmd"
    else
        printf '[MISSING] %s\n' "$cmd"
    fi
done
python3 -I -c 'import numpy, yaml; print("NumPy:", numpy.__version__); print("PyYAML:", yaml.__version__)'
set -o pipefail
./install.sh 2>&1 | tee ~/Research/openset-install.log
```

All dependency checks passed; NumPy 2.5.5 and PyYAML 6.0.3 imported in isolated mode. Installer check reported 15,883 MiB and AVX2 256-bit kernels. Native build used `-march=native`. The installer applied these patches in order:

```text
0001-ptq1-fast-path-and-rowsplit.patch
0002-k6-decode-state-fusions.patch
0003-x1-speculation.patch
0004-x2-multistream.patch
0005-adaptive-speculation.patch
0006-tool-turn-checkpoints.patch
0007-resume.patch
0008-attention-kernel.patch
0009-kvq-types.patch
0010-multi-resume.patch
```

Base: `prism-ml/Ternary-Bonsai-2-27B-gguf/Ternary-Bonsai-2-27B-PTQ1_0.gguf` (5.53G, 3m52s); sidecar: `unsloth/Qwen3.8-27B-GGUF/MTP/mtp-Qwen3.8-27B-Q4_0.gguf` (1.27G, 1m04s). Graft output: 851 base + 15 grafted tensors (266 MB), block_count 64 → 65. Final `~/.openset-llm/models/model.gguf`: 6,212,666,656 bytes (5.8G displayed); total `~/.openset-llm`: 7.5G. Native install completed without reported errors. Build log: `~/.openset-llm/build.log`.

Installer review: exact checkout's `--check` exits before creating install directories; missing dependencies auto-install via apt only, not dnf; installer uses pinned engine source and applies patches, native CMake build and CPU/RAM job limits. Release prebuilt SHA-256 check does not apply to native compilation. Model downloads use mutable Hugging Face `main` and check GGUF magic, not cryptographic hashes. No full supply-chain audit or independent model hash verification was performed. For a future reproducible install, after cloning explicitly check out `d47281c` before review and execution; do not run remote scripts blindly. Installer handles acquisition/build; no separate manual patch or compiler commands were executed.

### Launch and troubleshooting record

Prelaunch `free -h` showed 10 GiB available, 5 GiB swap used. Initial `./serve 2>&1 | tee ~/Research/openset-first-run.log` failed to bind <redacted>:8080. `sudo ss -ltnp 'sport = :8080'` identified python3 PID 5596 listening on <redacted>:8080; service identity beyond process name was not established and it was left untouched. `./serve --help` confirmed port and thread flags; `ss -ltn 'sport = :8088'` showed no listener. Relaunch:

```bash
./serve --host <redacted> --port 8088 2>&1 | tee ~/Research/openset-first-run-8088.log
```

Server reported model loaded and listening at 55.244s after launch. Runtime: eight threads, one stream, default context 4096 (no explicit context flag; `--ctx 4096` is available per help), thinking off, resume on, speculation automatically off on AVX2. Unused `blk.64` tensors are consistent with the grafted MTP head not being used in plain mode. Wildcard CORS and no API key remained unresolved. Browser chat at `http://<redacted>:8088`; API at `/v1`. No automatic startup or remote exposure.

```bash
# Exact recorded four-thread plain launch
./serve --host <redacted> --port 8088 --threads 4 --no-spec 2>&1 | tee ~/Research/openset-4thread-test.log
# Exact recorded four-thread speculative launch
./serve --host <redacted> --port 8088 --threads 4 --spec 2>&1 | tee ~/Research/openset-4thread-spec-test.log
```

Stop with Ctrl+C in the server terminal before switching modes; allow cooling. The server stays loaded between requests, and the observed temperature fell to 73°C without stopping it.

### Monitoring evidence and thermal history

| Test | Available memory (MB) | Temperature observation |
|---|---:|---|
| 1 | 4049 | 92°C snapshot |
| 2 | 3763 | 87–94°C reported |
| 3 | 4368 | 83–95°C reported, brief fluctuation |
| 4 | 4174 | 86–94°C reported |
| 5 | 4132 | 87–99°C reported, brief spike |
| 6 | 3888 | 87–97°C reported |
| Loaded idle | 3775 | 73°C snapshot |

Idle fans 3130/2908 RPM; T1 active 6156/5703; battery 24.5°C in both snapshots. Dashboard reports max/critical 84/100°C; these are thresholds, not observed maxima. `vmstat 1 5` idle: interval samples 79–83% idle, near-zero swap-in, zero swap-out and I/O wait. `vmstat 2 10` during eight-thread inference: 89–94% user, roughly 6–10% system, 0–1% idle, zero I/O wait and swap-out, occasional swap-ins; first row since boot excluded. This suggests CPU/resource contention rather than sustained paging in the sampled interval, not proof of the exact bottleneck. No synchronized clock or throttling measurements. User recalled a June Gemma4:12B thermal cutoff after >22 minutes of high heat; exact duration not independently verified. Do not use that anecdote as a safe run duration. Brief 99°C is reason to stop and cool, not to test the critical limit.

Monitoring commands recorded or suggested during session:

```bash
free -h
du -sh ~/.openset-llm
vmstat 1 5
vmstat 2 10
sensors
# optional live view if installed
watch -n 2 sensors
# exact log extraction for first test
grep -Ei 'prompt eval|eval time|tokens per second|tokens/s' ~/Research/openset-first-run-8088.log | tail -20
```

### 4. Six inference tests

These were exploratory tests, not an official benchmark suite. Prompts, output lengths, cache state, and sampling differed, so cross-row throughput comparisons are directional rather than controlled.

| Test | Mode | Threads | Generation | Output tokens | Generation time | Thermal observation | Evidence |
|---:|---|---:|---:|---:|---:|---|---|
| 1 | Bare-metal OS question | 8 | **0.76 tok/s** | 248 | 326.14759 s | 92°C snapshot | Detailed handoff; thermal value is a snapshot, not a range |
| 2 | TCP/UDP | 8 | **0.75 tok/s** | 68 | ~90 s | 87–94°C | Detailed handoff |
| 3 | TCP/UDP | 4 | **1.76 tok/s** | 38 | ~21 s | 83–95°C | Detailed handoff |
| 4 | Bare-metal OS question | 4 | **1.68 tok/s** | 238 | ~141 s | 86–94°C | Detailed handoff |
| 5 | Python, plain decoding | 4 | **1.77 tok/s** | 161 | ~91 s | 87–99°C | Throughput, tokens, and time visible in screenshot; thermal range from handoff |
| 6 | Python, speculative decoding | 4 | **2.07 tok/s** | 281 | 134.97447 s | 87–97°C | Server log for throughput, tokens, and exact time; thermal range user-reported |

### Exact benchmark prompts

T1 and T4 (bare-metal OS question; all tests ran under Linux, not a bare-metal runtime):

> Explain the difference between a bare-metal operating system and a conventional Linux application. Include the advantages and disadvantages of each when running a local language model. Limit your response to 200 words.

T2 and T3 (TCP/UDP conceptual question, not a network transport benchmark):

> Explain the difference between TCP and UDP. Give two practical use cases for each. Limit your answer to 60 words.

T5 and T6 (Python coding question):

> Write a Python 3 function that checks whether a TCP port is open on localhost using the socket module. Include a timeout and exception handling. Return only the code.

Use fresh chats for repeat comparisons; identical cache state and sampling were not verified.

| Test | Prompt tokens | Prompt time | Prompt tok/s | Evidence |
|---|---:|---:|---:|---|
| 1 | 374 | 99.21734 s | 3.77 | server log |
| 2 | 40 | ~15 s | 2.53 | UI |
| 3 | 38 | 9.8 s | 3.88 | UI |
| 4 | 52 | ~13 s | 3.85 | UI |
| 5 | 45 | ~11 s | 3.87 | UI |
| 6 | 52 | 13.42549 s | 3.87 | server log, task 10 |

These are processed token counts, not necessarily full context lengths; differences may reflect prefix reuse or template processing. UI times are rounded. T1 generation log: 326147.59 ms / 248 tokens (1320.44 ms/token, 0.76 tok/s). Separate MTP task 0 is not the coding run: 367 prompt tokens, 94.82385 s; 14 output tokens, 5.69726 s, reported 2.28 tok/s and 10/10 draft acceptance. The exact model-ready timestamp for speculative mode was not retained; 57.58 s refers to the resume log, not a confirmed ready timestamp.

#### Test 5: exact visible prompt

The attached screenshot shows this exact prompt:

> Write a Python 3 function that checks whether a TCP port is open on localhost using the socket module. Include a timeout and exception handling. Return only the code.

The same screenshot shows a 45-token prompt processed in 11 seconds at 3.87 tokens/s, followed by 161 generated tokens in 1 minute 31 seconds at 1.77 tokens/s. It also shows the plain-decoding response using an instance method (`sock.connect(...)`) inside a context manager. The code was assessed by inspection only; it was not executed.

#### Test 6: identical prompt, speculative decoding

The conversation states that Test 6 repeated the identical Python prompt in a fresh chat with speculative decoding enabled. The exact known launch command was:

```bash
./serve --host <redacted> --port 8088 \
    --threads 4 --spec 2>&1 | \
    tee ~/Research/openset-4thread-spec-test.log
```

The exact log-extraction command was:

```bash
grep -Ei 'prompt eval time|eval time|draft|accept' \
    ~/Research/openset-4thread-spec-test.log | tail -25
```

The relevant server-log lines were:

```text
0.39.466.412 I common_speculative_init_result: creating MTP draft context against the target model '/home/<redacted>/.openset-llm/models/model.gguf'
0.41.336.714 I spec common_specu: MTP chained drafts off: off by default (LLAMA_MTP_CHAIN=1 turns it on)
0.41.714.869 I srv    load_model: speculative decoding enabled: draft-mtp
2.38.093.940 I slot print_timing: id  0 | task 0 | prompt eval time =   94823.85 ms /   367 tokens (  258.38 ms per token,     3.87 tokens per second)
2.38.093.947 I slot print_timing: id  0 | task 0 |        eval time =    5697.26 ms /    14 tokens (  438.25 ms per token,     2.28 tokens per second)
2.38.093.954 I slot print_timing: id  0 | task 0 | draft acceptance = 1.00000 (   10 accepted /    10 generated), mean len =  3.00
5.10.094.027 I slot print_timing: id  0 | task 10 | prompt eval time =   13425.49 ms /    52 tokens (  258.18 ms per token,     3.87 tokens per second)
5.10.094.041 I slot print_timing: id  0 | task 10 |        eval time =  134974.47 ms /   281 tokens (  482.05 ms per token,     2.07 tokens per second)
5.10.094.060 I slot print_timing: id  0 | task 10 | draft acceptance = 0.76126 (  169 accepted /   222 generated), mean len =  2.52
```

The second task is the comparable coding run. It accepted **169 of 222** draft tokens, for logged acceptance **0.76126**, with logged mean draft length **2.52**. The accessible log also contains an earlier 14-token task with 10/10 acceptance; it is not substituted for the coding-run result.

The speculative output contained this defect:

```python
s.connect_ex((host, port))
return socket.connect_ex((host, port)) == 0
```

`connect_ex` is an instance method. The second line calls the `socket` module and would raise `AttributeError`; the shown `except OSError` would not catch it. The minimal correction is:

```python
return s.connect_ex((host, port)) == 0
```

This is an observed output defect, **not evidence that speculative decoding caused the defect**. A single differently sampled output cannot establish causation.

### 5. Screenshot observations kept separate from logs

The attached speculative-run health screenshot visibly shows a single moment at:

- CPU package: **89°C**
- Memory: **75.5%**, **3,888 MB available / 15.5 GB**
- Left fan: **6,156 RPM**
- Right fan: **5,701 RPM**
- Battery: **24.5°C**

Those are snapshots. They do not replace the user-reported Test 6 range of 87–97°C. The screenshot also exposes an environment-specific dashboard address; it is intentionally omitted here.

The original plain-run screenshot recorded with 4,132 MB available, 74% memory use, 6,138/5,680 RPM fans, and 24.5°C battery temperature. These values were verified against the visible screenshot.

## Derived comparisons

- Test 6 versus Test 5 generation rate: `(2.07 / 1.77 - 1) × 100` = **16.95% higher**.
- Highest versus first observed generation rate: `(2.07 / 0.76 - 1) × 100` = **172.37% higher**.
- Four-thread TCP/UDP versus eight-thread TCP/UDP: `(1.76 / 0.75 - 1) × 100` = **134.67% higher**.

These calculations are arithmetic only. Because prompt lengths, output lengths, sampling, and cache conditions were not controlled across all six tests, they must not be presented as general model speedups.

## Conclusions at session end

- Native inference on this Fedora 45 Haswell/AVX2 system was demonstrated in all six tests.
- Four-thread configurations were faster than the eight-thread observations in this exploratory series.
- MTP speculative decoding was confirmed active by the server log.
- The speculative coding run exceeded 2 tok/s and logged 76.126% draft acceptance.
- Plain 4-thread decoding remains the preferred default because it was consistent and its inspected coding output lacked the speculative run’s functional defect.
- Speculative decoding remains experimental and workload-dependent.
- Long-duration thermal safety was **not established**. A recalled thermal cutoff from June was not verified and is not treated as evidence of a safe threshold or duration.
- CORS and lack of authentication remain unresolved. Loopback binding is therefore important.
- No DA integration was completed.

## Remaining gaps and follow-up

Full raw server logs for all six tests, precise seed/sampling/cache settings, continuous thermal telemetry, benchmark harness runs, independent model hash verification and actual execution of generated code remain outstanding. OpenCode integration and authenticated API access were not attempted. The observed paired prose rates average 0.755 tok/s (8T) and 1.72 tok/s (4T), about 2.28×; the TCP/UDP answers and bare-metal answers were coherent but had caveats (UDP not invariably faster, HTTP/3 uses UDP, bare-metal does not guarantee deterministic performance or require reflashing). These are exploratory results, not controlled quality or speed claims.
