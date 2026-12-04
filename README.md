# Notes-maker
# YouTube Video to Notes

Paste a YouTube URL and your email. Get a styled notes document with an overview, notes per topic and a one-page cheat sheet.

![n8n workflow](docs/workflow.png)

## How it works

```mermaid
flowchart LR
  A[Form] --> B[Supadata transcript]
  B --> C[Format with timestamps]
  C --> D[Grouper LLM]
  D --> E[Split groups]
  E --> F[Loop: note writer + parser]
  F --> G[Build digest]
  G --> H[Intro + cheat sheet]
  H --> I[Assemble + style HTML]
  I --> J[Email attachment]
```

1. The form collects a YouTube URL and an email.
2. Supadata returns a timestamped transcript.
3. One LLM call splits the video into topic groups (about 3 topics each).
4. A loop writes notes per group, one at a time, to stay within free-tier limits.
5. A final call writes the intro and cheat sheet from compact per-group digests.
6. The document is assembled in video order and emailed as an HTML file.

## Setup

See [docs/setup.md](docs/setup.md).

## Samples

- [RAG explainer (15 min)](https://<username>.github.io/youtube-to-notes/samples/rag-notes.html)
- [C++ course (6 h)](https://<username>.github.io/youtube-to-notes/samples/cpp-notes.html)

Sample notes are generated from videos by their original creators: [credit and link each video here]. Please watch the originals.

## Limitations

- Needs captions, or paid transcription credits for videos without them
- Output is an HTML file (print to PDF from the browser)
- Very long videos depend on free-tier rate limits and your n8n plan's execution time limit

## Roadmap

- Bonus topics from a chosen reference site
- Timestamp links back into the video
- Notes that adapt to the user's preferred style

## License

MIT
