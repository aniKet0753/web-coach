# Page contract

A web-coach lesson page is just static HTML/CSS/JS. To participate in the loop it
must implement four things. [`examples/lesson-template.html`](../examples/lesson-template.html)
is a complete, copyable reference — this doc explains the pieces.

## 1. A `/send` POST helper

One function that posts a message to the server:

```js
async function post(text, tag) {
  await fetch('/send', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text, tag })
  });
}
```

`text` is what the coach receives; `tag` is `"chat"` for free-flow or
`"session-done"` for a graded submission.

## 2. Interactive answers stay local until DONE

Radios, `contenteditable` cells, sliders, textareas — hold their state in the DOM.
Nothing is posted as the user clicks around. This lets the coach grade one
complete submission instead of a stream of half-answers.

## 3. A DONE button

The heart of the contract. On click it **bundles every answer** into a single
structured message and posts it with `tag: "session-done"`. A good DONE payload:

- Lists each question, the user's answer, and (where the page can self-check)
  whether it was right.
- Includes worksheet choices **and the user's stated reasoning**.
- Ends with **explicit tasks for the coach** — e.g. *grade these, coach my
  misses, write the results into `<notes path>`, update my progress, and prepare
  the next page.*
- Disables the button after sending so a session is submitted once.

```js
doneBtn.onclick = () => {
  const payload = buildStructuredSummary();   // your page assembles this
  post(payload, 'session-done');
  doneBtn.disabled = true;
};
```

The more structured and explicit the payload, the better the coaching — the coach
acts on exactly what you send.

## 4. A chat panel that polls `chat.jsonl`

A textarea + send button for free-flow questions (`tag: "chat"`), and a message
log that polls the conversation every 3 seconds and renders it (user right, coach
left):

```js
async function pollChat() {
  const res = await fetch('/chat.jsonl', { cache: 'no-store' });
  const lines = (await res.text()).trim().split('\n').filter(Boolean);
  render(lines.map(JSON.parse));
}
setInterval(pollChat, 3000);
pollChat();
```

Conventions that make it feel right:

- **Enter** sends, **Shift+Enter** inserts a newline.
- Re-render only when the line count changes to avoid flicker.
- Scroll the log to the bottom on new messages.

## That's the whole contract

Everything else — layout, styling, calculators, diagrams, difficulty — is up to
the page. The coach only needs: a way to receive a structured DONE payload, a way
to receive free-flow chat, and a log it can write back into with `say.py`.
