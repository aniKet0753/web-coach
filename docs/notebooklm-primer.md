# Optional: 60-second topic primer videos with NotebookLM

web-coach pairs well with [NotebookLM](https://notebooklm.google.com/) as a
**source-grounded side helper**. For each topic you can generate a ~60-second
vertical "Short Video Overview," serve it right next to the lesson page, and let
the learner watch a factual, sources-only primer before answering.

This is entirely **optional**. The core loop never makes an outbound call. This
recipe uses the community [`notebooklm` CLI](https://github.com/) plus (for
captions) the OpenAI Whisper API — both require **your own** account and
credentials. See [privacy-and-compliance.md](privacy-and-compliance.md) for the
data-flow implications.

## Prerequisites

- The `notebooklm` CLI installed and logged in.
- A notebook that holds the week's sources (your concept notes, the design doc).
- (Captions) `ffmpeg` and an OpenAI API key.

## 1. Add the week's sources

```bash
notebooklm use <notebook>
notebooklm source add <file> --title "Week N — <topic>"
```

## 2. Generate the primer (runs for minutes)

```bash
notebooklm generate video --format brief -s <source-id> \
  "<a tight 60-second explainer prompt for this topic>" --wait --json
```

- `brief` → ~60s, 9:16 short (the default primer).
- `explainer` → longer classic Video Overview (use when a topic needs depth).
- `cinematic` → Veo-3, requires AI Ultra.

> **Gotcha:** `--wait` times out client-side at 600s while generation continues
> server-side. On timeout, poll `notebooklm artifact list` until the video leaves
> `pending`, then download. A ~50s clip has taken ~12 minutes to render.

## 3. Download next to the page

```bash
notebooklm download video <serve-dir>/videos/week-NN-brief.mp4
```

## 4. Embed it (auto-hides until the file exists)

Safe to ship in the page before generation finishes — the block reveals itself
once the `mp4` is present:

```html
<div class="card" id="vidcard" style="display:none">
  <video controls preload="metadata" crossorigin="anonymous"
         style="width:100%;max-width:420px" src="videos/week-NN-brief.mp4">
    <track default kind="captions" srclang="en" label="English"
           src="videos/week-NN-brief.vtt">
  </video>
</div>
<script>
fetch('videos/week-NN-brief.mp4', {method:'HEAD'})
  .then(r => { if (r.ok) document.getElementById('vidcard').style.display = ''; });
</script>
```

## 5. Always add captions

NotebookLM videos ship without subtitles. Generate WebVTT with Whisper:

```bash
ffmpeg -y -v error -i videos/week-NN-brief.mp4 -vn -ac 1 -ar 16000 -b:a 48k /tmp/wk.mp3
curl -s https://api.openai.com/v1/audio/transcriptions \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F file=@/tmp/wk.mp3 -F model=whisper-1 -F response_format=vtt \
  -o videos/week-NN-brief.vtt
```

## Workflow tip

Generate **next** week's primer at session-done time, so it is ready before the
learner opens the next page. Videos are English-only and grounded in the sources
you added — they will not invent facts outside your materials.
