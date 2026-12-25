# gemini-file-slicing

An agent skill that writes Gemini API requests which load only the parts of a file you need. It picks the documented file slicing options for PDFs, Word, PowerPoint and OpenDocument files, Excel and `.ods` spreadsheets, audio and video: page ranges, sheet and cell ranges, content layers, resolution, time offsets and frame rate. It plans a cheap skim followed by a detailed look at the part that matters, and checks the request for invalid options before you send it.

```
npx skills add arm-pz/gemini-file-slicing
```

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The helper needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `gemini-file-slicing` appears in your agent's skill list.

## Ask it things like

- "Only send pages 3 to 7 of this PDF to Gemini."
- "Gemini is billing the whole workbook. I just need sheet 2, cells A1:H50."
- "Clip this video from 20:00 to 25:00 for Gemini."
- "Our Gemini bill is huge because we upload 400-page reports every time."
- "Let my agent's tool return just pages 14-16 of the manual to Gemini."

## How it works

1. Classifies the file and checks the upload limits (50 MB per file, 1,000 PDF pages, 2,000 Office or OpenDocument pages or slides, 50,000 cells per sheet).
2. Chooses the slice: `page_options` for documents and slides, `spreadsheet_options` for spreadsheets, `start_offset`/`end_offset` for audio and video, plus `fps` and `content_layers` for video.
3. Picks layers and resolution for the question: `page_text` for text, `page_image` for charts and layout, `transcript` to find moments in a video.
4. When the location is unknown, skims cheaply first and then zooms in on the right range, reusing the same Files API URI.
5. Writes the Interactions API request, with the file block before the text prompt.
6. Runs `scripts/slice_check.py` on the JSON request to catch unknown fields, page 0, bad offsets, fps outside `(0, 24]` and video options outside static mode.

```
python3 scripts/slice_check.py request.json --pages 120
python3 scripts/slice_check.py request.json --json
python3 -m unittest discover -s scripts
```

Worked request bodies are in [`references/examples.md`](references/examples.md), and the full option tables are in [`references/options.md`](references/options.md).

## What it does not do

- Edit, split or convert PDFs and Office files.
- Interpret the numbers in a spreadsheet: use `data-readout`.
- Cut multi-agent or harness costs outside file inputs: use `economize-swarm` or `trim-agent-harness`.
- Invent API parameters. It uses only options in Google's docs and says so when a request needs something else.
- Call the Gemini API itself. The checker reads JSON only.

## Credit

Based on tip 32, "Request only the parts of a file you need with Gemini API file slicing controls", in News from Google's X Article [70 of our most helpful tips and prompts of 2026](https://x.com/NewsFromGoogle/status/2135763894199050439), and on Google's launch post [Introducing file slicing controls in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/) by Rohan Doshi and Ben Caine (Google DeepMind, 23 Nov 2026). Parameters, defaults and limits come from the Gemini API docs for [document processing](https://aistudio.google.com/docs/document-processing), [video understanding](https://aistudio.google.com/docs/video-understanding), [audio](https://aistudio.google.com/docs/audio) and [function calling](https://aistudio.google.com/docs/function-calling#file-inspection-options). This skill restates the method in its own words. Unofficial; not affiliated with Google.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, inputs, procedure, output shape and checklist |
| `scripts/slice_check.py` | Checks a JSON request against the documented slicing options |
| `scripts/test_slice_check.py` | 27 tests: `python3 -m unittest discover -s scripts` |
| `references/options.md` | Option tables, defaults, limits and MIME types |
| `references/examples.md` | Worked request bodies, including a tool result |
| `references/source-notes.md` | Sources and where the launch post and docs differ |
| `references/trigger-cases.md` | 12 trigger cases |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
