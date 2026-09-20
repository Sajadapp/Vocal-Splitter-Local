<p align="center">
  <img src="./docs/logo-v2.png" width="480" alt="VocalSplitter logo" />
</p>

<h1 align="center">VocalSplitter</h1>

<p align="center">
  <b>Vocals Out, Music Stays.</b><br />
  جداسازی وکال از هر آهنگ، کاملاً داخل مرورگر شما.
</p>

<p align="center">
  Official codebase for VocalSplitter: Local Vocal Separation with HTDemucs in the Browser<br />
  <b>Sajad Kazemi</b><br />
  Built with ONNX Runtime Web · WebGPU + WASM fallback
</p>

<p align="center">
  Search any song by how it sounds, not by what service you pay for.
</p>

<p align="center">
  🟢 build passing | 🟣 demo local-install | 🟢 status live | 💬 telegram join | 🟠 license MIT
</p>

<p align="center">
  <a href="#what-is-it">What is it</a> ·
  <a href="./README-FA.md">Hear the difference</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#install-in-chrome">Install</a>
</p>

> 🇮🇷 راهنمای فارسی: [README-FA.md](./README-FA.md)

## What is it

Separate vocals from music **locally in the browser** with the HTDemucs model. No paid API, no subscription, no audio upload.

## How it works

- Input via popup, resampled to 44.1 kHz
- Runs Demucs (`demucs-web`) with ONNX Runtime Web (WebGPU, fallback to WASM)
- Outputs `*_vocals.wav` + `*_instrumental.wav`
- First run downloads ~172MB model from Hugging Face and caches it in IndexedDB:
  `https://huggingface.co/timcsy/demucs-web-onnx/resolve/main/htdemucs_embedded.onnx`

## Install in Chrome

1. `npm install`
2. `npm run build`
3. Go to `chrome://extensions`, enable **Developer mode**
4. **Load unpacked** → select the `dist/` folder
5. Pin **Vocal Splitter — Local** and pick an audio file from the popup

## Rebuild

```bash
npm install
npm run build
```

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
