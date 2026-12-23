---
'mp4box': patch
---

Decode the text of WebVTT (`payl`), TTML, `tx3g` and plain text samples as UTF-8. Every byte became one character, so anything beyond ASCII was garbled. `tx3g` text with a byte order mark is decoded as UTF-16.
