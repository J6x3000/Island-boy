# Gemini sound synthesis specs — Island Boy

Designed by Google Gemini text model `models/gemini-flash-latest` on 2026-12-13 at Maa's request ("let Gemini make the sounds").
Gemini's Lyria audio/music generation was tried first and returned 429: zero free-tier quota on Maa's
Google AI Studio project (limit 0), same as image generation. So Gemini designed these detailed
procedural synthesis specs and the sounds are synthesized locally with WebAudio following them.

---

# Procedural WebAudio Sound Synthesis Specification

This specification provides production-grade parameters for generating 100% synthetic audio using the vanilla Web Audio API (`AudioContext`). No audio samples or convolver files are required.

---

## 1. Axe Chop into Palm/Leafy Trunk

A realistic chop combines an instantaneous impact impulse, high-frequency wood cleavage/splintering, a damp vegetal tear, and an acoustic cavity resonance representing the bulk of the trunk.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Impact Thump** | Sine Oscillator | Lowpass, 140 Hz, Q: 2.2 | 160 Hz $\to$ 42 Hz (exp, 0.045s) | A: 0.001s, D: 0.085s, S: 0, R: 0 | 0.086s |
| **2. Fiber Splinter** | Pink Noise | Bandpass, 1850 Hz, Q: 3.5 | N/A (Static Center) | A: 0.002s, D: 0.045s, S: 0, R: 0 | 0.047s |
| **3. Trunk Resonance** | Triangle Oscillator | Bandpass, 82 Hz, Q: 8.0 | 95 Hz $\to$ 78 Hz (lin, 0.18s) | A: 0.004s, D: 0.22s, S: 0, R: 0 | 0.224s |
| **4. Leaf/Fiber Tear**| White Noise | Peaking, 3400 Hz, Q: 1.8 (Gain: +6dB) + Highpass 1200 Hz | N/A | A: 0.012s, D: 0.09s, S: 0, R: 0 | 0.102s |

### Randomization Per Trigger
*   **Pitch Variance:** Layer 1 & 3 start frequency: $\pm 7\%$.
*   **Filter Cutoff:** Layer 2 Bandpass: $\pm 180\text{ Hz}$.
*   **Gain Skew:** Global chop gain $\pm 1.2\text{ dB}$; Layer 4 gain $\pm 2.5\text{ dB}$.
*   **Timing Jitter:** Layer 4 attack offset delayed by $0.003\text{s} - 0.008\text{s}$ post-impact.

### Mixing & Spatialization
*   **Relative Loudness:** $-3.0\text{ dBFS}$ peak.
*   **Distance Model:** `inverse`, `refDistance: 1.5`, `maxDistance: 60`, `rolloffFactor: 1.4`.
*   **Stereo Panning:** Standard positional `PannerNode` with HRTF panning.

---

## 2. Pickaxe / Axe Hit on Rock

Rock hits require high-energy, inharmonic metallic pings alongside wideband pulverized-granule transients without sounding like low-budget sci-fi lasers.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Tool Chink** | Sine Osc + Sine FM (Mod Index 1.8) | Highpass, 2400 Hz, Q: 1.2 | Carrier: 3820 Hz $\to$ 2900 Hz (exp, 0.06s) | A: 0.0005s, D: 0.055s, S: 0, R: 0 | 0.056s |
| **2. Stone Fracture**| Pink Noise | Bandpass, 950 Hz, Q: 4.5 | N/A | A: 0.001s, D: 0.028s, S: 0, R: 0 | 0.029s |
| **3. Ground Thud** | Triangle Oscillator | Lowpass, 180 Hz, Q: 1.0 | 220 Hz $\to$ 55 Hz (exp, 0.035s) | A: 0.001s, D: 0.045s, S: 0, R: 0 | 0.046s |
| **4. Grit/Debris** | White Noise (Granular pulses) | Highpass, 4500 Hz, Q: 0.7 | N/A | A: 0.015s, D: 0.14s (segmented drop), S: 0, R: 0 | 0.155s |

### Randomization Per Trigger
*   **FM Carrier Pitch:** $\pm 9\%$ to simulate varying striking angles.
*   **Debris Burst:** Trigger 3 micro-bursts of Layer 4 spaced randomly ($t + 0.01\text{s}, t + 0.035\text{s}, t + 0.062\text{s}$).
*   **Filter Center:** Fracture bandpass shifted between $800\text{ Hz}$ and $1150\text{ Hz}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-1.5\text{ dBFS}$ peak.
*   **Distance Model:** `inverse`, `refDistance: 2.0`, `maxDistance: 80`, `rolloffFactor: 1.1`.
*   **Stereo Panning:** Direct line-of-sight panning based on tool contact point.

---

## 3. Gathering Berries / Fiber / Mushrooms

Organic interactions require low-mass friction sounds, small stems rupturing, and minimal bass energy.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Foliage Rustle**| Pink Noise | Bandpass, 2200 Hz, Q: 1.4 | 1400 Hz $\to$ 2600 Hz (lin, 0.12s) | A: 0.02s, D: 0.18s, S: 0, R: 0 | 0.20s |
| **2. Stem Snap** | Triangle Oscillator | Bandpass, 750 Hz, Q: 6.0 | 880 Hz $\to$ 310 Hz (exp, 0.015s) | A: 0.001s, D: 0.022s, S: 0, R: 0 | 0.023s |
| **3. Leaf Wipe** | White Noise | Highpass, 3200 Hz, Q: 0.5 | N/A | A: 0.04s, D: 0.11s, S: 0, R: 0 | 0.15s |

### Randomization Per Trigger
*   **Timing:** Layer 2 (Snap) occurs with a randomized delay between $0.03\text{s}$ and $0.07\text{s}$ into the rustle.
*   **Frequency:** Snap pitch varied by $\pm 14\%$.
*   **Gain Envelope:** Rustle attack modulated between $0.015\text{s}$ and $0.04\text{s}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-14.0\text{ dBFS}$.
*   **Distance Model:** `exponential`, `refDistance: 0.5`, `maxDistance: 12`, `rolloffFactor: 2.5`.
*   **Stereo Panning:** Centered or anchored to player hands.

---

## 4. Eating Berries / Mushroom

Simulating mastication requires wet suction transients followed by low-velocity squishing noises, emphasizing formants around $800 - 2500\text{ Hz}$.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Saliva Click** | Sine Oscillator | Highpass, 1200 Hz, Q: 4.0 | 3200 Hz $\to$ 1100 Hz (exp, 0.008s) | A: 0.0005s, D: 0.012s, S: 0, R: 0 | 0.0125s |
| **2. Pulp Squish** | Pink Noise | Bandpass, 1400 Hz, Q: 2.8 | 900 Hz $\to$ 1600 Hz (lin, 0.06s) | A: 0.008s, D: 0.075s, S: 0, R: 0 | 0.083s |
| **3. Jaw Closure** | Sine Oscillator | Lowpass, 220 Hz, Q: 1.2 | 140 Hz $\to$ 55 Hz (exp, 0.04s) | A: 0.002s, D: 0.05s, S: 0, R: 0 | 0.052s |

### Trigger Sequence
An "eat" event consists of 3 distinct chew events triggered sequentially:
*   Chew 1: Full volume ($T_0$).
*   Chew 2: $T_0 + 0.14\text{s}$, $+10\%$ pitch, $-2\text{ dB}$.
*   Chew 3: $T_0 + 0.29\text{s}$, $-8\%$ pitch, $-4\text{ dB}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-8.0\text{ dBFS}$.
*   **Spatialization:** Non-diegetic / internal stereo pan ($L: -0.15, R: +0.15$).

---

## 5. Drinking Water

Drinking relies on throat swallow resonance, fluid displacement, and capillary surface agitation.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Fluid Gulp** | Sine Oscillator | Bandpass, 450 Hz, Q: 5.0 | 280 Hz $\to$ 620 Hz $\to$ 310 Hz (curve, 0.12s) | A: 0.015s, D: 0.11s, S: 0, R: 0 | 0.125s |
| **2. Throat Impact**| Triangle Oscillator | Lowpass, 160 Hz, Q: 1.5 | 110 Hz $\to$ 40 Hz (exp, 0.05s) | A: 0.003s, D: 0.07s, S: 0, R: 0 | 0.073s |
| **3. Liquid Bubble** | Sine Oscillator | Bandpass, 1200 Hz, Q: 12.0| 600 Hz $\to$ 1450 Hz (exp, 0.04s) | A: 0.001s, D: 0.04s, S: 0, R: 0 | 0.041s |

### Randomization Per Trigger
*   **Formant Modulation:** Gulp apex frequency $\pm 12\%$.
*   **Bubble Delay:** Layer 3 fires $0.05\text{s} - 0.09\text{s}$ after Layer 1 starts.
*   **Loop Stacking:** A full drinking cycle should trigger 2–4 gulps at intervals of $0.28\text{s} - 0.33\text{s}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-9.0\text{ dBFS}$.
*   **Pan:** Static center ($0.0$).

---

## 6. Footsteps: Sand vs. Grass (Alternating)

Footstep synthesis relies on foot-ground friction followed by structural compliance: Sand requires a broadband granular scrape with prolonged settlement, while grass requires multi-frequency blade shears and a firmer underlying soil impact.

### Sand Footstep Specs

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Heel Impact** | Pink Noise | Lowpass, 280 Hz, Q: 1.2 | N/A | A: 0.002s, D: 0.08s, S: 0, R: 0 | 0.082s |
| **2. Granular Drag**| White Noise | Bandpass, 1100 Hz, Q: 1.8 | 800 Hz $\to$ 520 Hz (lin, 0.18s) | A: 0.018s, D: 0.18s, S: 0, R: 0 | 0.198s |
| **3. Sand Settling** | Pink Noise | Highpass, 2400 Hz, Q: 0.8 | N/A | A: 0.04s, D: 0.12s, S: 0, R: 0 | 0.16s |

### Grass Footstep Specs

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Soil Thud** | Sine Oscillator | Lowpass, 110 Hz, Q: 1.0 | 145 Hz $\to$ 50 Hz (exp, 0.04s) | A: 0.001s, D: 0.06s, S: 0, R: 0 | 0.061s |
| **2. Blade Swish** | White Noise | Bandpass, 2800 Hz, Q: 2.2 | 3400 Hz $\to$ 1800 Hz (exp, 0.09s) | A: 0.005s, D: 0.09s, S: 0, R: 0 | 0.095s |
| **3. Foliage Snap** | Triangle Oscillator | Bandpass, 1600 Hz, Q: 5.0 | 1900 Hz $\to$ 700 Hz (lin, 0.015s) | A: 0.0005s, D: 0.02s, S: 0, R: 0 | 0.0205s |

### Left/Right Alternation Strategy
To prevent footstep fatigue, alternate acoustic weight:
*   **Left Foot:** Low frequencies accented ($+1.5\text{ dB}$ on Layer 1), Pan: $-0.08$.
*   **Right Foot:** Filter frequencies raised $+6\%$, Pan: $+0.08$, Attack shortened by $10\%$.
*   **Step Randomization:** Global pitch $\pm 5\%$, overall gain $\pm 1.0\text{ dB}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-11.0\text{ dBFS}$.
*   **Distance Model:** `inverse`, `refDistance: 1.0`, `maxDistance: 25`, `rolloffFactor: 1.8`.

---

## 7. Campfire: Continuous Loop

A realistic fire combines three asynchronous elements: a continuous low-frequency turbulent rumble, high-frequency hiss from micro-moisture venting, and discrete, randomized timber crackles/pops.

### Continuous Bed Generators

```
[Brownian Noise] ---> [Lowpass: 180Hz, Q:1.5]  ---> [Gain Node: Level 0.6]  ---+
                                                                               |---> Master Fire Bus
[White Noise]    ---> [Bandpass: 950Hz, Q:3.0] ---> [Gain Node: LFO AM]    ---+
                       (LFO: 1.8Hz Sine, depth: 0.35)                          |
                                                                               |
[Pink Noise]     ---> [Highpass: 4200Hz, Q:0.7]---> [Gain Node: Level 0.12] ---+
```

### Discrete Procedural Pops (Scheduled via JavaScript `setInterval` / `setTimeout`)
*   **Rate:** Average $3.5$ pops per second, uniformly distributed across $0.05\text{s} - 0.55\text{s}$ deltas.

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pop Core** | Sine Oscillator | Lowpass, 3200 Hz, Q: 0.5 | 780 Hz $\to$ 110 Hz (exp, 0.012s) | A: 0.0002s, D: 0.015s, S: 0, R: 0 | 0.0152s |
| **Explosive Burst** | White Noise | Bandpass, 2400 Hz, Q: 3.5 | N/A | A: 0.001s, D: 0.035s, S: 0, R: 0 | 0.036s |

### Mixing & Spatialization
*   **Relative Loudness:** Continuous bed: $-18.0\text{ dBFS}$; Discrete pops: $-9.0\text{ dBFS}$ peak.
*   **Distance Model:** `inverse`, `refDistance: 2.0`, `maxDistance: 45`, `rolloffFactor: 1.2`.

---

## 8. Day Birds (Species Chirp Patterns)

Avian vocalizations are produced by the syrinx, which yields pure, FM-modulated tones with minimal noise and steep frequency trajectories.

### Species A: High Singer (e.g., Warbler Pattern)
*   **Motif:** 3 down-swept chirps spaced by $0.04\text{s}$, followed by a sustained vibrato chirp.
*   **Waveform:** Pure Sine wave.
*   **Chirp 1-3:** Pitch: $4800\text{ Hz} \to 3200\text{ Hz}$ in $0.035\text{s}$. Gain: A: $0.003\text{s}$, D: $0.032\text{s}$.
*   **Chirp 4 (Terminal):** Pitch: $3600\text{ Hz} \to 4400\text{ Hz}$ in $0.11\text{s}$ with a $35\text{ Hz}$ vibrato (depth: $120\text{ Hz}$). Gain: A: $0.01\text{s}$, D: $0.10\text{s}$.

### Species B: Mourning Dove Style
*   **Motif:** Smooth, dual-tone coo.
*   **Waveform:** Sine wave through a Lowpass Filter ($800\text{ Hz}$, $Q: 4.0$).
*   **Phase 1:** Pitch: $340\text{ Hz} \to 470\text{ Hz}$ over $0.18\text{s}$. Gain: A: $0.04\text{s}$, D: $0.14\text{s}$.
*   **Phase 2 ($+0.08\text{s}$ delay):** Pitch: $450\text{ Hz} \to 390\text{ Hz}$ over $0.42\text{s}$. Gain: A: $0.06\text{s}$, D: $0.36\text{s}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-20.0\text{ dBFS}$ to sound distant.
*   **Reverb/Environment:** Route to synthetic feedback delay (Time: $0.18\text{s}$, Feedback: $0.4$, Lowpass: $2200\text{ Hz}$).
*   **Distance Model:** `exponential`, `refDistance: 10.0`, `maxDistance: 150`, `rolloffFactor: 0.9`.

---

## 9. Night Crickets

Crickets produce sound via stridulation, scraping their wings at high, stable resonant frequencies in bursts (chirps) containing distinct pulses.

### Layer Specifications (Single Pulse)

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Carrier** | Sine Oscillator | Bandpass, 4650 Hz, Q: 9.0 | Static 4650 Hz | A: 0.003s, D: 0.014s, S: 0, R: 0 | 0.017s |
| **Harmonic Grit** | Triangle Oscillator | Highpass, 8000 Hz, Q: 2.0 | Static 9300 Hz | A: 0.002s, D: 0.010s, S: 0, R: 0 | 0.012s |

### Temporal Sequencing Strategy
*   **Macro Grouping:** 1 Stridulation Event = 3 pulses separated by $0.022\text{s}$ gaps.
*   **Cycle Interval:** Event repeats every $0.85\text{s} \pm 0.08\text{s}$.
*   **Multi-cricket Chorus:** Instantiate 3 cricket nodes with base frequencies:
    *   Cricket 1: $4650\text{ Hz}$, Pan: $-0.65$.
    *   Cricket 2: $4920\text{ Hz}$, Pan: $+0.40$.
    *   Cricket 3: $4410\text{ Hz}$, Pan: $+0.85$.

### Mixing & Spatialization
*   **Relative Loudness:** Single insect: $-24.0\text{ dBFS}$.
*   **Distance Model:** `inverse`, `refDistance: 1.0`, `maxDistance: 35`, `rolloffFactor: 1.5`.

---

## 10. Shore Waves Loop

Waves are dynamic low-frequency energy sweeps paired with high-frequency turbulence and long relaxation decay tails.

### Architecture

```
[Pink Noise Buffer] ---> [Biquad: Bandpass (Modulated)] ---> [Gain Node (Modulated)] ---> Master Output
[White Noise Buffer]---> [Biquad: Highpass (Modulated)] ---> [Gain Node (Modulated)] --->
```

### Automation Modulation Cycles (Period = 8.5s)

```
Time:      0.0s -----------> 3.2s -----------> 4.8s ----------------------> 8.5s
Swell BP:  180Hz (Q:1.2)  -> 680Hz (Q:2.5)  -> 310Hz (Q:1.8)             -> 180Hz
Swell Gain:0.02           -> 0.85           -> 0.35                      -> 0.02
Foam HP:   1200Hz (Q:0.8) -> 3800Hz (Q:1.4) -> 2100Hz (Q:0.5)            -> 1200Hz
Foam Gain: 0.0            -> 0.42           -> 0.15                      -> 0.0
```

### Randomization Per Cycle
*   Cycle duration modulated: $7.5\text{s} - 10.2\text{s}$ per repetition.
*   Peak gain varied: $\pm 2.0\text{ dB}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-12.0\text{ dBFS}$ average.
*   **Stereo Width:** Pan sweeps gently across the stereo field ($-0.35 \to +0.35$) over the wave's duration.

---

## 11. UI Click

A tactile, professional UI click avoids harmonic sinusoids in favor of clean impulses and rapid, highly damped body resonance.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Primary Impulse** | Sine Oscillator | Highpass, 1800 Hz, Q: 0.7 | 4200 Hz $\to$ 600 Hz (exp, 0.003s) | A: 0.0001s, D: 0.004s, S: 0, R: 0 | 0.0041s |
| **2. Micro Clack** | Pink Noise | Bandpass, 2400 Hz, Q: 5.0 | N/A | A: 0.0005s, D: 0.009s, S: 0, R: 0 | 0.0095s |
| **3. Membrane Body** | Sine Oscillator | Lowpass, 550 Hz, Q: 1.8 | 480 Hz $\to$ 180 Hz (lin, 0.012s) | A: 0.0002s, D: 0.014s, S: 0, R: 0 | 0.0142s |

### Randomization
*   *None.* UI feedback must remain acoustically consistent for interaction clarity.

### Mixing
*   **Relative Loudness:** $-8.0\text{ dBFS}$.
*   **Spatialization:** Pure 2D bypass (direct to `audioContext.destination`).

---

## 12. Jump Whoosh + Land Thud

A physical displacement whoosh paired with a two-material impact profile (body mass settling onto granular/vegetal terrain).

### Sequence A: Jump Takeoff Whoosh

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Air Push** | Pink Noise | Bandpass, Sweep, Q: 1.6 | 320 Hz $\to$ 950 Hz $\to$ 400 Hz (0.18s) | A: 0.035s, D: 0.145s, S: 0, R: 0 | 0.18s |

### Sequence B: Landing Thud (On Grass/Sand)

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Skeletal Thump** | Sine Oscillator | Lowpass, 120 Hz, Q: 1.4 | 160 Hz $\to$ 38 Hz (exp, 0.06s) | A: 0.001s, D: 0.09s, S: 0, R: 0 | 0.091s |
| **2. Gear Compression**| Pink Noise | Bandpass, 800 Hz, Q: 2.2 | 1200 Hz $\to$ 450 Hz (exp, 0.08s) | A: 0.004s, D: 0.11s, S: 0, R: 0 | 0.114s |
| **3. Surface Scatter** | White Noise | Highpass, 1800 Hz, Q: 0.9 | (Sand: 1.2kHz / Grass: 2.8kHz) | A: 0.008s, D: 0.16s, S: 0, R: 0 | 0.168s |

### Mixing & Spatialization
*   **Relative Loudness:** Whoosh: $-14.0\text{ dBFS}$; Landing: $-4.0\text{ dBFS}$.
*   **Distance Model:** `inverse`, `refDistance: 1.5`, `maxDistance: 40`, `rolloffFactor: 1.3`.

---

## 13. Tree Falling Event

A multi-stage programmatic sound event running across $\approx 3.5\text{ seconds}$.

```
T0.0s                  T0.6s          T1.2s             T2.1s                T3.4s
|--- 1. Creak/Strain ---|-- 2. Crack --|--- 3. Whoosh ---|-- 4. Impact Thump --|
                                                         |-- 5. Leaf Canopy Crash --|
```

### Stage Details

#### 1. Creaks & Strains ($0.0\text{s} - 0.7\text{s}$)
*   **Layer:** Sawtooth through Bandpass ($620\text{ Hz}$, $Q: 7.0$).
*   **Pitch Mod:** Triangle LFO at $14\text{ Hz}$ modulating pitch between $180\text{ Hz}$ and $340\text{ Hz}$.
*   **Gain Envelope:** A: $0.15\text{s}$, D: $0.45\text{s}$.

#### 2. Structural Trunk Fracture Snap ($0.6\text{s} - 0.85\text{s}$)
*   **Layer A:** White Noise via Bandpass ($1600\text{ Hz}$, $Q: 3.0$). Gain: A: $0.001\text{s}$, D: $0.06\text{s}$.
*   **Layer B:** Triangle Osc ($420\text{ Hz} \to 85\text{ Hz}$, exp, $0.08\text{s}$). Gain: A: $0.001\text{s}$, D: $0.12\text{s}$.

#### 3. Air Descent Whoosh ($1.2\text{s} - 2.2\text{s}$)
*   **Layer:** Pink Noise via Lowpass sweeping $250\text{ Hz} \to 850\text{ Hz}$.
*   **Gain Envelope:** A: $0.6\text{s}$, D: $0.4\text{s}$, peaks right at impact.

#### 4. Ground Mass Impact Thump ($2.1\text{s} - 3.0\text{s}$)
*   **Layer A:** Sine Osc ($95\text{ Hz} \to 28\text{ Hz}$, exp, $0.35\text{s}$). Gain: A: $0.002\text{s}$, D: $0.65\text{s}$.
*   **Layer B:** Brownian Noise via Lowpass ($160\text{ Hz}$, $Q: 2.0$). Gain: A: $0.005\text{s}$, D: $0.45\text{s}$.

#### 5. Leaf Canopy Collateral Crash ($2.15\text{s} - 3.5\text{s}$)
*   **Layer:** White Noise via Highpass ($1800\text{ Hz}$, $Q: 0.5$).
*   **Gain Envelope:** A: $0.08\text{s}$, D: $1.2\text{s}$ (long, decaying flutter).

### Mixing & Spatialization
*   **Relative Loudness:** Overall event peaks at $-0.5\text{ dBFS}$.
*   **Distance Model:** `linear`, `refDistance: 5.0`, `maxDistance: 120`, `rolloffFactor: 0.6`.

---

## 14. Swing Whoosh (Tool through Air)

Whooshes require an asymmetric profile: a progressive build, an aggressive pitch peak at maximum velocity, and a fast trailing decay.

### Layer Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Vortex Core** | Pink Noise | Bandpass, Dynamic, Q: 2.0| 240 Hz $\to$ 980 Hz $\to$ 310 Hz (0.16s) | A: 0.065s, D: 0.095s, S: 0, R: 0 | 0.16s |
| **2. Blade Whistle** | Sine Oscillator | Peaking, 1800 Hz, Q: 3.5 | 600 Hz $\to$ 1450 Hz $\to$ 420 Hz (0.11s) | A: 0.04s, D: 0.07s, S: 0, R: 0 | 0.11s |
| **3. Low Displacement**| Triangle Oscillator | Lowpass, 240 Hz, Q: 1.0 | 180 Hz $\to$ 85 Hz (lin, 0.14s) | A: 0.03s, D: 0.11s, S: 0, R: 0 | 0.14s |

### Randomization Per Trigger
*   **Velocity Factor ($v$):** Scaled between $0.85$ and $1.15$:
    *   Filter peak frequency multiplied by $v$.
    *   Total duration multiplied by $\frac{1}{v}$.
    *   Overall gain adjusted by $\pm 1.5\text{ dB}$.

### Mixing & Spatialization
*   **Relative Loudness:** $-7.0\text{ dBFS}$.
*   **Stereo Pan:** Sweeps dynamically from $-0.3$ to $+0.3$ across the duration.

---

## 15. Crafting Taps (Wood / Stone Knocking)

Dry, hollow impacts modeled after struck resonant bars or idiophones, featuring high initial transient spikes and tuned body decay modes.

### Wood Tap Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Contact Click** | White Noise | Highpass, 3500 Hz, Q: 1.0 | N/A | A: 0.0002s, D: 0.006s, S: 0, R: 0 | 0.0062s |
| **2. Primary Mode** | Triangle Oscillator | Bandpass, 587 Hz (D5), Q: 14.0 | Static 587 Hz | A: 0.001s, D: 0.075s, S: 0, R: 0 | 0.076s |
| **3. Secondary Mode**| Sine Oscillator | Bandpass, 1480 Hz, Q: 10.0 | Static 1480 Hz | A: 0.001s, D: 0.035s, S: 0, R: 0 | 0.036s |

### Stone Tap Specifications

| Layer | Source / Waveform | Filter Type, Freq, Q | Pitch Envelope | Gain Envelope (A / D / S / R) | Duration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Contact Chink** | Sine Oscillator | Highpass, 2800 Hz, Q: 2.0 | 4800 Hz $\to$ 2200 Hz (exp, 0.015s)| A: 0.0002s, D: 0.018s, S: 0, R: 0 | 0.0182s |
| **2. Dense Body** | Sine Oscillator | Bandpass, 1120 Hz, Q: 18.0 | Static 1120 Hz | A: 0.0005s, D: 0.045s, S: 0, R: 0 | 0.0455s |
| **3. Surface Grate** | Pink Noise | Bandpass, 3100 Hz, Q: 4.0 | N/A | A: 0.002s, D: 0.025s, S: 0, R: 0 | 0.027s |

### Randomization Per Trigger
*   **Pitch Mod:** Transpose all oscillator frequencies by semitone intervals: $[-2, -1, 0, +1, +2]$.
*   **Gain Decoupling:** Modulate Layer 1 vs Layer 2/3 gain ratios by $\pm 12\%$.

### Mixing & Spatialization
*   **Relative Loudness:** $-6.0\text{ dBFS}$.
*   **Spatialization:** Centered or hand-positioned stereo pan.

---

## 16. Psychedelic Trip Onset

A slow, shimmering, detuned swell constructed via additive phase-beating sine waves, low-frequency filter sweeps, and an active multi-tap feedback loop.

### Core Oscillators (Phase-Beating Cluster)

```
Osc 1: Sawtooth (110.0 Hz) -> [Lowpass: Sweeping 200Hz -> 2800Hz] -> [Pan: -0.6] --+
Osc 2: Sawtooth (110.8 Hz) -> [Lowpass: Sweeping 200Hz -> 2800Hz] -> [Pan: +0.6] --+
Osc 3: Sine     (221.5 Hz) -> [Bandpass: 850Hz, Q: 4.0]            -> [Pan: -0.2] --+-> Master Trip Bus
Osc 4: Sine     (443.2 Hz) -> [Peaking: 1200Hz, Gain: +6dB]        -> [Pan: +0.2] --+
Osc 5: Sine     (887.0 Hz) -> [Gain modulated by 0.2Hz LFO]        -> [Pan:  0.0] --+
```

### Noise Shimmer Layer
*   **Source:** Pink Noise.
*   **Filter:** Bandpass with modulated center frequency: $1200\text{ Hz} \to 5400\text{ Hz}$ via a $0.08\text{ Hz}$ sine LFO ($Q: 6.5$).
*   **Gain Envelope:** Slow swell: Attack: $4.5\text{s}$, Sustain: $1.0$, Release: $3.0\text{s}$.

### Pure WebAudio Delay Network (Convolver-Free Reverb)
Route $40\%$ of the Master Trip Bus output into two cross-fed delay nodes:
*   **Delay Left:** Delay Time: $0.375\text{s}$, Feedback Gain: $0.62$, Lowpass Filter: $1800\text{ Hz}$.
*   **Delay Right:** Delay Time: $0.500\text{s}$, Feedback Gain: $0.58$, Lowpass Filter: $1600\text{ Hz}$.

### Mixing & Spatialization
*   **Relative Loudness:** Swells smoothly from $-\infty\text{ dBFS}$ to $-4.0\text{ dBFS}$ peak.
*   **Stereo Width:** Full wide-stereo field automation.

---

## Realism Tips for Procedural Audio

### 1. The Anatomy of Real Transients
Physical impacts are dominated by high-energy broadband bursts that occur within the first **1 to 5 milliseconds**. If an attack envelope rises too slowly ($>0.005\text{s}$), the sound will feel mushy, rubbery, and synthetic.
*   *Implementation:* Always use `exponentialRampToValueAtTime` for decays and start non-zero to produce instant pressure changes:
```javascript
gainNode.gain.setValueAtTime(0.0001, now);
gainNode.gain.setValueAtTime(1.0, now + 0.001); // 1ms impact
gainNode.gain.exponentialRampToValueAtTime(0.0001, now + decayTime);
```

### 2. High-Q Resonances Provide Material Identity
Wood, stone, and bone are distinguished by their resonant ring-down modes:
*   **Wood:** Damped resonance, low-to-mid frequencies ($120\text{ Hz} - 600\text{ Hz}$), low Q factors ($2.0 - 6.0$).
*   **Stone:** Stiff structural modes, mid frequencies ($800\text{ Hz} - 2200\text{ Hz}$), high Q factors ($10.0 - 20.0$).
*   **Metal:** Non-harmonic partials, high frequencies ($2500\text{ Hz} - 8000\text{ Hz}$), extremely high Q factors ($20.0 - 50.0$).
Layering a damped, resonant bandpass filter driven by an instantaneous noise pulse will yield a convincing strike on almost any material.

### 3. Noise Colors Matter
*   **White Noise:** Flat spectrum. Sounds like static, digital hiss, or escaping steam. Rarely found untreated in nature.
*   **Pink Noise ($1/f$):** Equal energy per octave. Ideal for foliage, leaves, wood breaks, impacts, wind, and organic friction.
*   **Brownian/Red Noise ($1/f^2$):** Low-frequency dominant. Essential for ground hum, heavy log drops, distant thunder, and burning fire beds.

### 4. Avoiding the "Machine Gun" Effect
The human brain quickly detects and rejects repeated identical waveforms:
*   Never reuse a single parameter set across calls. 
*   Vary at least three independent axes per trigger: **pitch ($\pm 3 - 8\%$)**, **filter frequency ($\pm 5 - 12\%$)**, and **relative layer offsets ($\pm 2 - 10\text{ms}$)**.
*   Decouple transient layers from body resonance layers so their relative balance changes with every interaction.

### 5. Common Pitfalls That Sound "Fake/Synthy"
1.  **Linear Decays:** Linear decay ramps (`linearRampToValueAtTime`) sound robotic and abrupt. Acoustic energy dissipates logarithmically; always use exponential decay curves.
2.  **Starting at Zero Frequency:** Pitch envelopes sweeping from $0\text{ Hz}$ produce laser-like chirps. Start at the strike frequency and drop abruptly to the resting resonance frequency (e.g., $180\text{ Hz} \to 45\text{ Hz}$).
3.  **Missing Micro-Delays:** In real collisions, physical phenomena occur in rapid succession: the surface crunches, the structure yields, and debris scatters. Offsetting layers by just $3\text{ms} - 15\text{ms}$ will instantly make synthetic impacts feel tangible and real.