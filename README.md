# VIETSUB AI PRO — starter build 0.1

A mobile-first PWA + Capacitor Android starter for automatic speech transcription, Vietnamese translation, editable SRT subtitles and AI voice-track generation.

## Current capabilities
- Mobile-first responsive web interface; installable PWA shell.
- Upload video to a Node.js server.
- FFmpeg extracts audio and splits it into 8-minute chunks, so long files are not constrained by a single transcription request.
- OpenAI Whisper transcription with timestamps; GPT translation to natural Vietnamese; editable subtitle list; SRT and JSON project downloads.
- Optional continuous AI voice-over MP3 download.
- Capacitor Android project configuration included.

## Important current limitations
This is a runnable starter, not a finished commercial editor. The generated voice is currently one continuous narration track (up to the TTS endpoint's input limit), not speaker-matched or time-aligned per subtitle. The app does not yet mux the voice or burn subtitles into the source video, and does not yet export a rendered MP4. The editor can download SRT and voice audio separately. Long jobs are processed synchronously in one HTTP request; a production deployment should use a durable job queue, resumable uploads, object storage, progress events, and cleanup policies.

## Requirements
- Node.js 20+
- FFmpeg binary provided by `ffmpeg-static` (server platform must be supported)
- An OpenAI API key with access to transcription, chat completion and speech endpoints
- A server with sufficient disk, memory and CPU. Video duration is not hard-coded, but practical limits depend on hosting, storage, request timeouts and API quotas.

## Run locally
```bash
npm install
cp .env.example .env
# Edit .env and set OPENAI_API_KEY
npm start
```
Open `http://localhost:3000` on desktop or phone. To access from a phone on the same Wi-Fi, open `http://<computer-LAN-IP>:3000` (configure firewall accordingly). For public use, deploy behind HTTPS and a reverse proxy configured for large uploads and long requests.

## Android wrapper
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Build/sign the APK from Android Studio. For production, point the app at a deployed HTTPS backend; do not bundle API keys in the APK.

## Security / operations before public launch
- Keep `.env` private and never expose the API key to the browser.
- Add authentication, per-user quotas, upload validation, malware scanning, rate limiting and consent/rights checks.
- Use a background worker and job database; do not rely on a single long-running request.
- Encrypt storage, set retention/deletion controls, and automatically delete temporary source files.
- Configure upload limits and reverse-proxy timeouts intentionally.
- Review translated subtitles before publication; machine translation can make errors, especially with slang, names and overlapping dialogue.
