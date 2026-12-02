# Silent Subtitles (v2)

Live: https://chasestanley91-gif.github.io/silent-subtitles/

A silent, mobile-first page: you read a question out loud, the answer appears as on-screen subtitles, and the page waits for the next question. No speech, beeps, or playback.

Open the link on your phone, paste an API key in Settings (xAI or OpenAI — stored only on the phone), put the phone on silent, tap Start, and allow the microphone.

**v2** captures raw PCM and sends 16 kHz mono WAV to speech-to-text (iOS MediaRecorder mp4 is not used). On iPhone, Auto mode tries Safari dictation first and falls back to cloud WAV if that fails.

Needs https for mic access. No API key is embedded in this repo.
