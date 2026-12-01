# AI VTuber Autonomous Studio — iPhone starter v1

A no-build, no-server, no-paid-API prototype designed to be edited and tested from iPhone Safari.

## Included
- Autonomous topic rotation and timed self-initiated speech while the page remains open and active
- Korean browser text-to-speech using `speechSynthesis`
- Simple rule-based replies to user messages
- Editable character persona, topics, and speaking interval
- Local conversation history/settings via `localStorage`
- Emergency stop
- Basic service worker cache for GitHub Pages HTTPS hosting

## Important limitations
This is an **autonomy workflow prototype**, not an LLM-powered AI yet. Replies are rule-based/template-generated. It does not connect to YouTube, CHZZK, SOOP, Live2D, VTuber Studio, or any streaming encoder. It cannot keep running reliably when iOS Safari is backgrounded, the phone is locked, or the app is suspended. Browser speech voices vary by iOS version and installed system voices.

## Deploy from iPhone
1. Extract the ZIP in the iOS Files app.
2. Create a public GitHub repository, for example `ai-vtuber-mobile`.
3. Upload `index.html`, `manifest.json`, and `sw.js` to the repository root (not the enclosing folder).
4. In repository Settings → Pages, choose Deploy from a branch → `main` → `/ (root)` → Save.
5. Open the published HTTPS Pages URL in Safari.
6. Tap **음성 테스트** once, then tap **자율 방송 시작**. Keep Safari in the foreground for testing.
7. Optional: Safari Share → Add to Home Screen.

## Privacy
No remote API is called. Settings and conversation history remain in the browser's local storage. Clearing Safari website data can erase them.

## Next engineering milestone
Replace `reply()` and `autonomousLine()` with a local inference adapter or a secured backend adapter. Do not put API keys in `index.html` or any public GitHub repository. Then add platform chat adapters, Live2D parameter control, and a dedicated streaming host.
