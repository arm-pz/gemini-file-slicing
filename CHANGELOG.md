# Changelog

## 0.1.0 (2026-12-25)

- Initial release. Writes Gemini API requests that load only the needed parts of PDFs, Office and OpenDocument files, spreadsheets, audio and video, using the documented file slicing options (page ranges, sheet and cell ranges, content layers, resolution, time offsets, fps). Plans a cheap skim followed by a detailed zoom, and checks requests for invalid options.
- Source credit: News from Google, X Article "70 of our most helpful tips and prompts of 2026", tip 32, https://x.com/NewsFromGoogle/status/2135763894199050439; Google blog "Introducing file slicing controls in the Gemini API", https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/; Gemini API docs for document processing, video, audio and function calling. Method restated in our own words.
- `scripts/slice_check.py`: validates a JSON request body or content block, including slices inside `function_result`, and estimates page-image tokens. Standard library only.
- Tests: 27 script tests pass; `check_skill.py` 0 fail, 0 warn; 12 trigger cases reviewed by hand, not executed in a live session.
