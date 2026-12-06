# Week 3: OFDM link between two ADALM-PLUTOs

One computer runs the transmitter (`ofdm_tx_pluto.grc`), the other runs the receiver (`ofdm_rx_pluto_definitive.grc`). Both use the same OFDM settings:

- 868 MHz carrier, 1 MS/s
- 64-point FFT with a 16-sample cyclic prefix
- 8 data subcarriers (±1…±4) and 4 pilot subcarriers (±5, ±6)
- BPSK header, QPSK payload, 50-byte packets plus a 4-byte CRC32

## Frames, packets and M

- **Packet:** the data, 50 bytes + 4-byte CRC = 54 bytes.
- **Frame:** the radio signal that carries one packet. It is 30 OFDM symbols of 80 samples each = **2,400 samples**:

  | Part | OFDM symbols | Purpose |
  |---|---|---|
  | Sync word 1 | 1 | Two identical halves, used to detect the frame start |
  | Sync word 2 | 1 | Channel and integer frequency-offset estimation |
  | Header (BPSK) | 1 | Carries the payload length |
  | Payload (QPSK) | 27 | The 54 bytes as 216 QPSK symbols |

  The TX sends frames back to back: 1,000,000 / 2,400 ≈ **417 frames/s**.
- **M:** a detection score the receiver computes for every incoming sample. Nothing is transmitted for it. When M crosses the **RX Sync Threshold**, the receiver declares one frame start (ideally one detection per frame).

---

## TX flowgraph (`ofdm_tx_pluto.grc`)

| Block | What it does |
|---|---|
| **Vector Source** | Repeats the test payload: bytes 0, 1, …, 49. |
| **Stream to Tagged Stream** | Cuts the byte stream into 50-byte packets and tags each with its length (`packet_len`). |
| **OFDM Transmitter** | Turns each packet into a frame. It adds the CRC32, builds the header, maps the header to BPSK and the payload to QPSK, places the symbols and pilots on the subcarriers, runs the IFFT, adds the cyclic prefix, and puts the two sync words in front. |
| **Multiply Const** (TX Digital Scale, 0.04) | Scales the signal into the DAC's ±1 range. The OFDM output peaks at about 17, and 17 × 0.04 ≈ 0.68 leaves headroom so the peaks don't clip. |
| **FMComms2 Sink** | Sends the samples over USB to the Pluto and sets frequency, sample rate, bandwidth and **TX Attenuation**. The Pluto consumes samples at exactly 1 MS/s, so this block also paces the whole flowgraph. It's used instead of the PlutoSDR Sink because that block's attenuation callback is broken in GNU Radio 3.10.1. |
| **TX Spectrum** (QT GUI Frequency Sink) | Shows the spectrum of what is sent to the Pluto. This proves the software is running, not that the Pluto is radiating. |
| **TX Monitor** (embedded Python) | Taps the OFDM Transmitter output and counts `packet_len` tags to show "packets sent" and pkt/s (≈ 417). A lower rate means the TX laptop is falling behind. |
| **Function Probe + Label** | Polls the monitor and shows the "Status" line. |
| **`tx_capture`** (File Sink, disabled) | Optional recording of the transmitted samples. |

## RX flowgraph (`ofdm_rx_pluto_definitive.grc`)

**Radio input and displays**

| Block | What it does |
|---|---|
| **PlutoSDR Source** | Receives samples from the Pluto at `center_freq + rx_freq_corr` with manual **RX Gain**. |
| **RX Spectrum** (Frequency Sink) | Spectrum of the raw received signal: the signal hump, noise floor, offset and clipping. |
| **`rx_capture`** (File Sink, disabled) | Optional recording of the raw samples. |

**Detection and frequency correction**

| Block | What it does |
|---|---|
| **`rx_sync`** (Schmidl & Cox OFDM synchronizer) | Computes M on every sample. Output 1 is a "1" at each detected frame start; output 0 is the fine frequency-offset estimate. See the next section. |
| **`rx_delay`** (Delay, 80 samples) | Delays the samples by one OFDM symbol so they line up with the detector's outputs, which arrive late because of its moving averages. |
| **`rx_cfo_osc`** (Frequency Modulator, sensitivity −2/64) | Turns the fine offset estimate into a complex sinusoid that rotates the opposite way. |
| **`rx_cfo_mixer`** (Multiply) | Multiplies the samples by that sinusoid, removing the fine frequency offset. |

**Header path**

| Block | What it does |
|---|---|
| **`rx_hpd`** (Header/Payload Demux) | On each trigger, cuts out the first 3 symbols (sync 1, sync 2, header) and removes their cyclic prefixes. It then waits for the header parser to say how long the payload is, and cuts out that many payload symbols. |
| **`rx_hdr_fft`** (FFT) | Converts the 3 header-path symbols to the frequency domain (one value per subcarrier). |
| **`rx_chanest`** (OFDM Channel Estimator) | Uses the two known sync words to measure the channel on each subcarrier and the **integer** frequency offset (whole subcarriers). It removes the sync symbols and passes the header symbol on, tagged with the estimates. |
| **`rx_hdr_eq`** (Frame Equalizer, simple DFE) | Corrects the header symbol's gain and phase per subcarrier using those estimates. |
| **`rx_hdr_ser`** (OFDM Serializer) | Takes the 8 data subcarriers out of the symbol and puts them in a row. |
| **`rx_hdr_demod`** (Constellation Decoder, BPSK) | Converts each header value to a bit. |
| **`rx_hdr_parser`** (Packet Header Parser) | Checks the header and sends the payload length (plus the channel and offset info) to `rx_hpd` as a message. If the header is bad, the frame is dropped. |

**Payload path**

| Block | What it does |
|---|---|
| **`rx_pl_fft`** (FFT) | Converts the 27 payload symbols to the frequency domain. |
| **`rx_pl_eq`** (Frame Equalizer, simple DFE, **soft output**) | Corrects gain and phase on each subcarrier and follows slow changes through the frame using the pilots. Soft output means it outputs the real noisy symbols instead of the nearest ideal point, which is why the constellation shows noise. |
| **`rx_pl_ser`** (OFDM Serializer) | Puts the 8 data subcarriers of each symbol in a row: 216 QPSK symbols per frame. |
| **Payload constellation** (Constellation Sink) | Plots those symbols. Tight clouds mean a clean signal; wide clouds mean noise; points squashed toward the centre mean clipping. |
| **`rx_pl_demod`** (Constellation Decoder, QPSK) | Picks the nearest QPSK point for each symbol, giving 2 bits each. |
| **`rx_pl_repack`** (Repack Bits) | Packs the 2-bit values into bytes. |
| **`rx_crc`** (CRC32, check mode) | Checks the CRC and passes the 50 bytes on only if it is correct; frames with errors are dropped. |
| **UChar to Float + Decoded Bytes** (Time Sink) | Plots the decoded bytes as the 0…49 sawtooth. If it stops moving, nothing is being decoded. |

**Monitoring**

| Block | What it does |
|---|---|
| **RX Monitor** (embedded Python) | Counts detections (from `rx_sync` output 1), samples, and packets that passed the CRC. It reports pkt/s, % received (packets / (samples / 2,400)), detections/s and the total frequency offset. |
| **Function Probe + Label** | Polls the monitor and shows the "Link" line. |

**Sliders**

| Slider | Effect |
|---|---|
| **RX Gain** | Receiver amplification. Too low: the receiver's own noise starts to matter. Too high at close range: clipping. |
| **RX Sync Threshold** | The M level that counts as a frame start (safe range ≈ 0.55–0.9, default 0.8). |
| **RX Frequency Correction** | Retunes the receiving Pluto by ±50 kHz to cancel the crystal offset between the two Plutos. |

---

## How frames get detected (Schmidl & Cox)

### 1. The preamble has two identical halves

Sync word 1 uses only the **even** subcarriers. An OFDM symbol with only even subcarriers repeats itself after half a symbol, so in the time domain it consists of two identical halves of

$$L = \frac{N}{2} = \frac{64}{2} = 32 \text{ samples.}$$

The cyclic prefix (the last 16 samples copied to the front) comes before them.

### 2. The detector compares each half with the next

For every received sample position $d$, with received samples $r(n)$, the detector computes:

$$P(d) = \sum_{m=0}^{L-1} r^*(d+m)\, r(d+m+L)$$

(the correlation of the last 32 samples with the 32 before them)

$$R(d) = \sum_{m=0}^{L-1} \left| r(d+m+L) \right|^2$$

(the energy in the window)

$$M(d) = \frac{|P(d)|^2}{R(d)^2}$$

- **Inside noise or normal data**, which don't repeat, the products in $P$ have random phases and largely cancel, so $M \approx 0$.
- **When the window covers the two identical halves**, every product $r^*(n)\,r(n+L)$ has the same phase. They add up, $|P| \approx R$, and $M \approx 1$.
- **Because of the cyclic prefix**, M stays near 1 over a short **plateau** of about 16 samples instead of a single point. The detector marks the middle of the region above the threshold as the frame start.

### 3. Effect of noise

With signal power $S$ and noise power $N_0$ (SNR $\rho = S/N_0$), the noise doesn't correlate between the halves, so $P \approx L\,S$, while it does add energy, so $R \approx L\,(S + N_0)$:

$$M \approx \left( \frac{S}{S+N_0} \right)^2 = \left( \frac{\rho}{1+\rho} \right)^2$$

| SNR | Typical M on the preamble |
|---|---|
| 10 dB | ≈ 0.83 |
| 20 dB | ≈ 0.98 |
| 30 dB | ≈ 0.998 |

This is the average value. Because M is computed from only 32 samples, it fluctuates, so detection starts failing before the average reaches the threshold.

### 4. Threshold

A frame start is declared when $M(d) > \text{threshold}$.

- **Too high (≥ 0.9):** weak frames don't reach it and are missed. At 20 dB SNR in simulation: 0.95 → 42 %, 0.99 → 0 %.
- **Too low (< ≈ 0.54):** a second, weaker partial match inside each frame (M just under 0.5) also triggers. Detections double from 417/s to 834/s. The false start keeps the receiver busy while the real frame passes, so real frames are lost (≈ 30–60 % at 0.50–0.53, 0 % at 0.45).
- **0.8** sits in the middle of the safe window.

### 5. The same sum gives the frequency offset

If the TX is $\Delta f$ above the RX tuning, each sample is rotated by an extra $e^{j 2\pi \Delta f\, n / f_s}$. The second half is $L$ samples later, so

$$P(d) \approx e^{\,j 2\pi \Delta f L / f_s} \sum |s|^2 \quad\Rightarrow\quad \hat{\varphi} = \angle P(d) = \frac{2\pi \Delta f L}{f_s}$$

$$\Delta f_{\text{fine}} = \frac{\hat{\varphi}\, f_s}{2\pi L} = \frac{\hat{\varphi}\, f_s}{\pi N}$$

- **Correction:** `rx_cfo_osc` and `rx_cfo_mixer` remove this by rotating every sample by $-\hat{\varphi}/L$, i.e. $-2\hat{\varphi}/N$, per sample.
- **Range:** the angle only works within $\pm\pi$, so the fine estimate covers $|\Delta f| < f_s/N = 15.6$ kHz (one subcarrier spacing).
- **Larger offsets:** the channel estimator measures the whole-subcarrier part $k$ from the sync words. The total offset shown on the Link line is

$$\Delta f = \Delta f_{\text{fine}} + k\,\frac{f_s}{N}$$

### 6. After detection

A detection only marks a frame start. The frame still has to pass:
1. the header decode and its check, which gives the payload length
2. the payload CRC32, where all 216 QPSK symbols must land in the correct quadrant

A frame counts in pkt/s only if it passes both.

---

## Reading the Link line

| Display | Meaning | Normal |
|---|---|---|
| detections/s | Times M crossed the threshold | ≈ 417 (one per frame) |
| pkt/s | Packets that passed the CRC | ≈ 417 |
| % received | Packets / (samples / 2,400) | 100 % |
| freq. offset | TX carrier relative to RX tuning (fine + integer part) | Whatever the two crystals give, typically within a few kHz to tens of kHz |

- **Small overshoots above 417** come from timing: samples arrive in 33 ms USB buffers and the label divides by wall-clock time.
- **Detections well above 417:** false detections (threshold too low).
- **Detections below 417:** frames are missed (weak signal or threshold too high).
- **Detections ≈ 417 but fewer pkt/s:** frames are found but fail the CRC (noise or clipping).
