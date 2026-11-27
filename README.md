# LQ Speech to Text

A small web app that turns speech into text, with Vietnamese as the default language.

## Features

- **Speak**: live dictation from the microphone (Web Speech API). Works in Safari on iPhone and in Chrome.
- **Audio file**: transcribe an MP3, M4A, WAV, MP4 or MOV file. Runs Whisper in the browser, so the audio stays on your device. Choose Tiny, Base or Small (Small is best for Vietnamese).
- Edit the text, Copy, Share, Download as `.txt` (with your own file name, Vietnamese names are fine) or Clear.

## Files

- `index.html` is the whole app.
- `lq-speech-to-text-icon.png` is the 180x180 Home Screen icon (add your own, with this exact name).

## Publish on GitHub Pages

1. Put `index.html` and `lq-speech-to-text-icon.png` in the repo and commit both.
2. Turn on Pages for the repo and wait 1-2 minutes.
3. On iPhone: delete any old shortcut, quit Safari, open the page, then Share > Add to Home Screen.

## Notes

- Live dictation needs an internet connection (the browser's speech service does the recognition).
- The file model downloads once (about 75 MB, 150 MB or 480 MB) and is cached afterwards.
- Small can be slow or run out of memory on older iPhones; use Base if it fails.
