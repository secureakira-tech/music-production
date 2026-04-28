# Mastering Process — Pro Musica Tulsae (Cathedral Recording)

Paste this entire document into a new Claude context window along with the audio file to be mastered.

---

## Context

These settings were dialled in for a choral/vocal recording made in a **cathedral-reverberant acoustic space** by **Pro Musica Tulsae**. The room produces:
- A long reverb tail with metallic "brassiness" in the 3–5 kHz range
- Muddiness accumulating around 300–480 Hz
- Low-level background noise floor
- Subsonic rumble below 60 Hz

All parameters below are calibrated for this specific space and should transfer directly to other recordings made in the same venue.

---

## Instructions for Claude

You are mastering a WAV audio file. The file has been uploaded. Apply the following processing chain **in order** using Python (`wave`, `numpy`, `scipy` — no external libraries needed). Output a new WAV file.

---

## Processing Chain

### Step 1 — Read & Convert
- Read the WAV with Python's `wave` module
- Convert samples to `float64` for processing
- Preserve original channel count, sample width, and sample rate

### Step 2 — High-Pass Filter (Rumble Removal)
- **Type:** Butterworth high-pass, order 4
- **Cutoff:** 60 Hz
- Removes subsonic room rumble and DC offset

### Step 3 — Spectral Noise Reduction
- **Method:** Spectral subtraction (Boll-style)
- **FFT size:** 4096 samples
- **Hop size:** 1024 samples
- **Over-subtraction factor:** 1.6
- **Spectral floor multiplier:** 0.06 (prevents musical noise)
- **Noise profile:** estimated from the quietest 5% of frames
- Process each channel independently

### Step 4 — EQ Chain (apply all in sequence)

| Band | Type | Frequency | Gain | Q / Slope | Purpose |
|------|------|-----------|------|-----------|---------|
| 1 | Low shelf | 120 Hz | –2.0 dB | S = 0.7 | Tighten low end without losing body |
| 2 | Peaking bell | 310 Hz | –5.0 dB | Q = 1.4 | Primary mud removal (room resonance / vocal chest) |
| 3 | Peaking bell | 480 Hz | –2.5 dB | Q = 1.0 | Secondary muddiness / vocal congestion |
| 4 | Peaking bell | 3200 Hz | –4.0 dB | Q = 1.8 | Cathedral reverb brassiness / metallic ring |
| 5 | Peaking bell | 5000 Hz | –2.0 dB | Q = 2.0 | Sibilance harshness smeared by reverb tail |
| 6 | High shelf | 10000 Hz | +2.0 dB | S = 0.7 | Restore upper-air shimmer lost from mid cuts |

Use Audio-EQ-Cookbook bilinear-transform coefficients for all filters. Apply with `sosfiltfilt` (zero-phase, forward+backward pass) to avoid phase distortion.

### Step 5 — Soft-Knee Limiter
- **Threshold:** 0.93 (of full scale)
- **Knee width:** 0.10
- Apply cosine soft-knee curve between `threshold − knee/2` and `threshold + knee/2`
- Hard clip anything above knee end (should be negligible)

### Step 6 — Normalise
- Target peak: **–0.5 dBFS**
- Scale the entire file so the loudest sample hits this level

### Step 7 — Write Output
- Same sample rate, channel count, and bit depth as input
- Output filename: `[original_name]_mastered.wav`

---

## Ad-hoc Edits

### Removing a transient (clap, cough, chair scrape, etc.)
If there is an unwanted transient at a known timestamp:
1. Identify start and end time in seconds
2. Apply a **400 ms cosine fade-out** immediately before the event
3. Zero (silence) the event itself
4. Apply a **400 ms cosine fade-in** immediately after the event
5. This preserves the reverb decay on both sides so the edit is inaudible

```python
# Example: remove event at t_start–t_end seconds
fade_samples = int(0.40 * sr)
clap_start = int(t_start * sr)
clap_end   = int(t_end   * sr)
region_start = clap_start - fade_samples
region_end   = clap_end   + fade_samples

pre  = audio[region_start:clap_start].copy()
post = audio[clap_end:region_end].copy()

t_pre  = np.linspace(0, np.pi/2, len(pre))
t_post = np.linspace(np.pi/2, 0, len(post))
fade_out = (np.cos(t_pre)  ** 2)[:, None]   # for stereo; drop [:, None] for mono
fade_in  = (np.cos(t_post) ** 2)[:, None]

gap = np.zeros((clap_end - clap_start, audio.shape[1]))  # or shape (n,) for mono
replacement = np.concatenate([pre * fade_out, gap, post * fade_in], axis=0)
audio[region_start:region_end] = replacement
```

---

## YouTube Video Export

After mastering, combine the audio with a static title card to produce a YouTube-ready MP4.

### Title card spec
- Resolution: **1920 × 1080**
- Background: Deep navy-black gradient (`#080812` → `#0e0e20`), radial vignette
- Font: **Lora** (Italic for title, Regular for composer/performers)
  - Path on this system: `/usr/share/fonts/truetype/google-fonts/Lora-Variable.ttf`
  - Italic path: `/usr/share/fonts/truetype/google-fonts/Lora-Italic-Variable.ttf`
- Layout (vertically centred, all text centred horizontally):
  - Gold ornament line (with diamond centrepoint) above title
  - Title in Lora Italic 108 pt, near-white `(240, 235, 225)`
  - Composer in Lora Regular 52 pt, gold `(212, 175, 100)`
  - Gold ornament line
  - Ensemble in Lora Italic 38 pt, `(180, 172, 155)`
  - Soloists / roles in Lora Regular 34 pt, `(180, 172, 155)`
  - Gold ornament line below performers

### Pro Musica Tulsae credit lines (use these exactly, update per piece)
```
Lamento della Ninfa          ← update per piece
Claudio Monteverdi           ← update per piece
Pro Musica Tulsae            ← fixed
Akira Brand,  Soprano        ← update per piece
Ryland Angel,  Conductor     ← fixed
```

### FFmpeg encode command
```bash
ffmpeg -y \
  -loop 1 -framerate 1 -i titlecard.png \
  -i mastered_audio.wav \
  -c:v libx264 -preset slow -crf 18 \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,format=yuv420p" \
  -c:a aac -b:a 320k -ar 44100 \
  -shortest \
  -movflags +faststart \
  output_youtube.mp4
```

**Settings rationale:**
- `crf 18` — visually lossless for a static frame; file stays small (~13 MB for 5 min)
- `aac 320k` — YouTube's highest accepted quality tier, avoids double-compression artefacts
- `movflags +faststart` — metadata at file start so YouTube can begin processing before full upload

---

## Checklist

- [ ] High-pass applied (60 Hz)
- [ ] Noise reduction applied
- [ ] All 6 EQ bands applied in order
- [ ] Soft limiter applied
- [ ] Normalised to –0.5 dBFS
- [ ] Any transients removed with crossfade
- [ ] Title card generated with correct text
- [ ] MP4 exported with correct ffmpeg flags
