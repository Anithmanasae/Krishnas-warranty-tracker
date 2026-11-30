# Instructions for Claude

## Presenting PDFs

Whenever I ask for a PDF (a new one, an export, or an updated version), present it like this, every time:

1. **Preview:** show the PDF in the side panel so I can read it without downloading it. Send it with `SendUserFile` and `display: "render"`.
2. **Download:** also give me a download card for the same file. Send it a second time with `SendUserFile` and `display: "attach"`.

Always do both, in that order. Never send a PDF with only one of them, and never give only a file path or link.
