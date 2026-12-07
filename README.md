# Look Again

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

A field guide for whatever is in front of you. Open the camera (or upload a
photo), point it at a leaf, a wire, a stone or a machine, and ask what you are
actually seeing.

**Live app:** https://knu-acc3.github.io/look-again/

![Look Again screenshot](docs/screenshot.png)

## What it does

- Opens the rear camera on a phone, falls back to a photo upload anywhere else.
- Answers with a Pollinations vision model through
  [Pollinations Connect](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md#-drop-in-button-no-build-step),
  so every visitor spends their own balance instead of a shared key.
- Keeps the conversation going with follow-up questions about the same photo.
- Can read an answer aloud with a Pollinations text-to-speech model.
- Ships a sample photo so reviewers can try it without a camera.

The field guide is instructed to name what it can actually see, give one
concrete visual detail, and say when it is unsure. Answers are not authoritative:
it is a way to look closer, not a determination.

## Privacy

The photo stays in the tab. It is sent to the Pollinations API only when you
ask a question, and it is never uploaded anywhere else. The access key lives in
`sessionStorage` and disappears when the tab closes.

## How it uses Pollinations

| Step | Model | Endpoint |
|---|---|---|
| Answer a question about the photo | `google/gemini-3.7-flash`, falling back to `qwen/qwen3-vl-30b-a3b-instruct` | `POST /v1/chat/completions` |
| Read an answer aloud | `openai/tts-1` (`nova`) | `GET /audio/{text}` |

Sign-in uses the `<polli-connect>` drop-in, so no App Key and no pasted keys.
The page passes `budget="1"` and `expiry="1"` so a visitor approves at most $1
for one day.

## Run locally

Any static server works. The camera needs `localhost` or HTTPS:

```sh
python3 -m http.server 8899
# open http://127.0.0.1:8899/
```

No build step, no dependencies, one HTML file.

## Browser support

Camera capture uses `getUserMedia` and needs a secure context (HTTPS or
localhost). On browsers without camera access, the upload button and the sample
photo still work. The app is usable on desktop and mobile.

## License

MIT
