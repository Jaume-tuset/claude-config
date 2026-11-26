---
name: pdf-to-markitdown
description: Convert PDFs, Word, Excel, PowerPoint and HTML files to Markdown with MarkItDown before reading them, so they cost far fewer tokens. Use whenever the user shares or points to one of those files.
---

# Convert documents to Markdown before reading

Before reading any PDF, Word (.docx), Excel (.xlsx), PowerPoint (.pptx) or HTML file the user shares:

1. Convert it first with MarkItDown:
   `markitdown "archivo.pdf" -o "archivo.md"`
2. Read the generated `.md` file instead of the original.

Rules:
- If `markitdown` fails because a dependency is missing, tell the user the exact error. Do not read the original file directly as a fallback.
- If the file is already plain text, Markdown, CSV, JSON or source code, read it directly. MarkItDown is only for the formats above.
- If the file is a format MarkItDown does not support, read it directly and say so.
