FORTIS PRODUCT-TO-TABLE

GitHub Pages: replace index.html only. Keep the PNG in the same directory.
The image also has an embedded fallback. The embedded JSON and the previous
browser storage key are unchanged, so existing browser project data is retained.
The gear icon contains JSON import/export/link controls. Project progress and
saved papers are in a collapsed panel in Workspace. Click any goal tile to edit
its goal or open its weekly work.

Chat: on GitHub Pages or in a local HTML file, faculty chat is a LOCAL discussion
log, not a shared conversation. It is included in exported project JSON.
For actual shared messages, run the OPTIONAL Python server (no dependencies):
  python server.py
Open http://127.0.0.1:8080. Shared messages are stored in chat.json (created on
first send), and open chat panels refresh every three seconds. This server
synchronizes CHAT ONLY; research edits are still browser-local as before.
For a faculty network, set FORTIS_PASSWORD before using --host 0.0.0.0 and
use a school-approved HTTPS reverse proxy; do not expose plain HTTP publicly.
Use access restricted to faculty. Do not enter student or confidential data.
Chat uses self-selected department labels, not verified individual identities.
The server retains the latest 300 messages. Back up chat.json separately.
Do not commit private chat history or student records to a public repository.

Six-week schedule starts Dec 7, 2026, assumes winter break Dec 21–Jan 1 and no class Jan 18. Existing three-week project data migrates to weeks 1, 3, and 6 respectively. New weeks 2, 4, and 5 are editable. Update index.html; optional chat server should also be updated for custom class names.
