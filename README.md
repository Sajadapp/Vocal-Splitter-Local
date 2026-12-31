<p align="center">
  <img src="./docs/logo-v2.png" width="720" alt="VocalSplitter logo" />
</p>

<h1 align="center">VocalSplitter</h1>

<p align="center">
  <b>Vocals Out, Music Stays.</b><br />
  جداسازی وکال از هر آهنگ، کاملاً داخل مرورگر شما.
</p>

<p align="center">
  Separate a track into two WAV files in Chrome: vocals and instrumental.<br />
  HTDemucs · ONNX Runtime Web · WebGPU with WASM fallback
</p>

<p align="center">
  <a href="https://github.com/Sajadapp/Vocal-Splitter-Local/releases/download/v0.1.0/vocal-splitter-local-dist.zip">Download v0.1.0</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#install-in-chrome">Install</a>
</p>

> 🇮🇷 راهنمای فارسی: [README-FA.md](./README-FA.md)

Your audio stays in Chrome. The first run downloads a model of about 172 MB. Keep the popup open while it processes your file.

<img src="docs/popup-done-fa.png" width="380" alt="Persian popup with separate downloads for vocals and instrumental audio">

## How it works

- Input via popup, resampled to 44.1 kHz
- Runs Demucs (`demucs-web`) with ONNX Runtime Web (WebGPU, fallback to WASM)
- Outputs `*_vocals.wav` + `*_instrumental.wav`
- First run downloads ~172MB model from Hugging Face and caches it in IndexedDB:
  `https://huggingface.co/timcsy/demucs-web-onnx/resolve/main/htdemucs_embedded.onnx`

## Install in Chrome

1. Download the extension ZIP from [Releases](https://github.com/Sajadapp/Vocal-Splitter-Local/releases/tag/v0.1.0).
2. Extract it and locate the folder containing `manifest.json`.
3. Go to `chrome://extensions`, enable **Developer mode**
4. **Load unpacked** → select the folder containing `manifest.json`
5. Pin **Vocal Splitter — Local** and pick an audio file from the popup

## Rebuild

```bash
git clone https://github.com/Sajadapp/Vocal-Splitter-Local.git
cd Vocal-Splitter-Local
npm ci
npm run check
npm run build
```

Load the generated `dist/` folder in Chrome using steps 3–5 above.

## Limitations

- Heavy model: speed depends on CPU/GPU/RAM and track length. Keep the popup open until it finishes.
- Output is WAV (use Audacity/FFmpeg for MP3).
- May be imperfect on live recordings, heavy effects, choirs, or human-like instruments.

## Privacy

Only the user-selected file is read. No access to history, cookies, or tabs. Network permission is only for downloading the public model.

## Credits

Processing core from [demucs-web](https://github.com/timcsy/demucs-web) (MIT) + [ONNX Runtime Web](https://onnxruntime.ai/). Check model license before public distribution.

---

## جداکننده صدای خواننده — افزونه محلی کروم

جداسازی وکال از موزیک بدون API و بدون آپلود، با مدل HTDemucs داخل مرورگر. در اجرای اول مدل ~۱۷۲ مگابایتی از Hugging Face دانلود و در IndexedDB کش می‌شود.
