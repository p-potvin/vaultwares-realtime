# vault-explorer livestream (raw import)

Imported verbatim from `vault-explorer` on **Wed, 08 Jul 2026**. This is a
straight code copy to migrate the live-stream translation feature out of
Vault Explorer — **not yet integrated** into vaultwares-realtime. Nothing was
removed from vault-explorer.

## What this is

Real-time spoken-language translation for a live audio source: it captures audio
(system loopback or an HTTPS stream), transcribes with Parakeet ASR, translates,
and speaks the result back with Kokoro TTS — with audio ducking and a lag
catch-up algorithm.

## Files

| File | Role |
| --- | --- |
| `python-scripts/stream_translator.py` | HTTPS-stream translator: ffmpeg captures a stream URL → Parakeet ASR → GoogleTranslator → Kokoro TTS playback. Entry: `main()` with `stream_url`, `--voice`, `--lang`, `--threshold`, `--volume`. |
| `python-scripts/livestream_translator.py` | Loopback variant (system audio capture) of the same pipeline. |
| `js/livestream.js` | Renderer UI: the `livestream` tab controls, console, visualizer. |
| `src/livestream.js` | Electron main IPC: spawns the python translator, streams stdout back. |
| `powershell/Start-StreamTranslator.ps1` | Standalone launcher script. |

## Dependencies to reproduce

- Python: `sounddevice`, `numpy`, `kokoro_onnx`, `deep_translator`, `pycaw`,
  `huggingface_hub`, and **`vault_explorer.parakeet_wrapper.ParakeetV3Wrapper`**
  (the Parakeet ASR wrapper — must be provided or replaced by this project's own
  ASR engine, e.g. faster-whisper).
- The `LOOPBACK` sentinel selects `livestream_translator.py`; any other value is
  treated as a stream URL and runs `stream_translator.py`.

## IPC contract (from src/livestream.js)

- `start-livestream` `{ streamUrl, voice, lang, threshold, volume }` → spawns
- `stop-livestream` → kills the process
- emits `livestream-log` (stdout lines) and `livestream-visualizer` (`[VISUALIZER]:` band levels)

## Integration notes

- The ASR here is Parakeet (NeMo); vaultwares-realtime is faster-whisper based.
  Integration should replace `ParakeetV3Wrapper` with the native realtime engine.
- Torrent/debrid policy does not apply here (pure A/V translation).
