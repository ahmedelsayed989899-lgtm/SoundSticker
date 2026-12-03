# SoundSticker

Android app (Capacitor 8 + Kotlin/Media3) that trims a video, preserves its original audio, and exports a square H.264 + AAC MP4 source file. Arabic (default, RTL) and English. The exported MP4 is **not** claimed to be a WhatsApp audio sticker; WhatsApp compatibility and its private audio-sticker format remain unverified.

## State
Source foundation only; Android compilation and device behavior are not yet verified:
splash, home, import, editor (trim handles, volume, mute, live waveform), real processing with real progress and cancel, preview, saved stickers, local packs, WhatsApp detection/handoff, settings, **sample inspector**.

## Honest limits
- WhatsApp has no public API to import an audio sticker. The app opens WhatsApp and you finish in its creator. It never claims success.
- Files without audio are labelled "silent animated clip", never "audio sticker".
- The real sound-sticker format is **unknown**. No sample has been successfully inspected, so the five-second editor limit is only a provisional app setting, not a confirmed WhatsApp limit. See `docs/WHATSAPP_FORMAT_FINDINGS.md`.
- Silent WebP pack export for the official WhatsApp pack API is not implemented. Packs are local collections; "export" saves their MP4s to the gallery.
- Storage uses Capacitor Preferences (JSON), not SQLite.
- The included eight Node tests validate classification rules only; they do not test Android encoding, WhatsApp acceptance, or installation.

## Swap the export engine
`src/services/export-engine.js` registers engines with `{id, label, verifiedByWhatsApp, export(), cancel()}`. Add one for the real format and make it active.

See `BUILD.md` and `tests/MANUAL.md`.
