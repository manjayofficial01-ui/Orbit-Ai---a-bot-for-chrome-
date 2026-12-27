# Orbit AI

An independently branded, Grok-inspired, bring-your-own-provider Chrome AI assistant. Not affiliated with xAI, Grok, OpenAI or Google.

This is a fresh reconstruction from the requirements and partial diffs pasted into the conversation, not a recovered copy of the inaccessible previous project. Prior chat data and credentials are NOT included. No false claim is made that the old application's unseen implementation or browser tests were preserved.

## What this is for

Most browser AI assistants meter you with expiring credits, lock you to one vendor's models, or collect page content in the background. Orbit is the opposite shape, and these are the properties that matter when comparing it:

- **Bring your own key, any OpenAI-compatible endpoint over HTTPS** — OpenAI, xAI, OpenRouter, a custom gateway, or a local Ollama server. Plain HTTP is accepted only for `localhost` / `127.0.0.1`, so a LAN IP endpoint is not allowed. No credits, no quota that Orbit controls, no account.
- **Local models first-class** — point it at `http://localhost:11434/v1` and nothing leaves the machine.
- **Site access your way** — per-site prompts by default; Settings → Context → **Full access — all sites** grants the optional `<all_urls>` host once (revocable there, reflected honestly at boot, never a required permission) so the agent, page context, fetches and the check-in work on any site without per-site prompts. Orbit's own action approvals are a separate, always-on gate.
- **Supervised automation** — Agent mode proposes at most 3 page actions per step and every state-changing step needs your explicit approval (an opt-in **Hands-free reading** setting in Settings → Context lets read-only steps — snapshots, extracts, scrolls, waits — run without asking; clicks, typing and navigation always ask; an opt-in **Autopilot** setting runs everything but a form-submitting Enter on its own). `press` is limited to non-activating keys. Orbit never submits a form on its own initiative — a submit-capable button or link is only touched if you approve that exact step, and the approval dialog names the site it will happen on.
- **Zero telemetry** — no analytics, no Orbit server, no content script running until you grant a site. The `dist/` tree is auditable. There are no npm dependencies and nothing is fetched at runtime; the one third-party component is the OCR engine under [`vendor/`](vendor/VENDOR.md), which is copied into `dist/` at build time, hash-pinned in that file, and checked by a test.
- **Open source (MITNC-1.0)** — read every line before you load it.

Provider inference is still billed by your provider, and the same page content you attach is still sent to that provider. Those trade-offs are spelled out in [docs/SECURITY.md](docs/SECURITY.md).

## Install (no build required)
1. Extract this ZIP into a permanent folder.
2. Open chrome://extensions in Chrome 116 or newer.
3. Enable Developer mode.
4. Click Load unpacked and select orbit-ai/dist, the folder containing manifest.json.
5. Pin Orbit and click its toolbar icon on a normal webpage.
6. Open Settings → Connection, choose a provider and enter your API key. **Fetch models** lists what the endpoint advertises; **Test connection** sends one small live request to the model you selected and tells you whether it actually answers. They are separate because a provider can refuse the list while your model works fine — and a listed model is not proof it generates.
7. Choose a discovered model (or type an exact compatible model ID), select the API format, then Save connection. The endpoint-bound key is reused on later browser restarts.
8. Send your first message. The provider may charge for inference and hosted tools.

Do not delete the extracted folder while using the unpacked extension. This package is not a Chrome Web Store release.

## Included functionality
- Native side panel and full-tab workspace with deliberate ownership handoff.
- One active editing workspace, enforced with a Web Lock. Close the other workspace and select Try again to return.
- OpenAI, xAI, OpenRouter, Ollama and custom compatible provider profiles, plus a keyless **Arena relay** (arena.ai driven in a dedicated tab through your own signed-in session — Orbit never clicks Google or legal buttons for you).
- Separate Chat Completions and Responses adapters. Stateless message replay; streaming SSE and JSON fallback.
- Automatic model discovery with GET /models, cached per endpoint, plus manual model-ID fallback. No model names are hardcoded.
- **Arena dock** — a slim live bar at the top of Orbit (panel and workspace): Arena's status (signed in / generating / answer ready), the latest answer inline, and Connect/Open-tab buttons. arena.ai forbids being embedded in any page, so the dock mirrors what Orbit's relay sees instead of framing the site.
- **Arena research pipeline** — `/research <question>` or Agent menu → Research with Arena sends one question to your chosen Arena model, streams the brief into the transcript, fans it out to every other roster persona under a role of its own (verify the claims / challenge the gaps / plan the implementation), and synthesizes a decision-ready plan. The flow is two-sided: the real arena.ai can also render inside Orbit's dock (workspace/float): the extension overrides arena.ai's framing headers locally — a deliberate, revocable exception, scoped to arena.ai sub-frames only — and the relay drives the embedded frame directly, so runs never jump tabs. The dock's ten-second peek fingerprints the relay surface, and when it holds an answer Orbit never ingested — including one you typed into Arena yourself — it offers **Pull into Orbit**, with a one-click fan-out that costs no Arena credit. A login wall pauses the run as a sign-in card and resumes on its own after you finish Google's screens. The supervised agent can call the same things mid-run with `research_arena` and `ask_persona` — both spend your credits, so both go through the approval gate.
- Stop, explicitly regenerate the latest answer, copy answers/code and export Markdown including references and source URLs.
- Search local conversation titles; delete any chat from its × control in the list; delete individual messages from their Delete button; navigate recently opened conversations with Back/Forward; regenerate and export from the header; responsive history drawer.
- Automatic active-tab context: every message you send attaches a fresh, privacy-filtered text snapshot of the page you're looking at (default on; off in Settings → Context, and skipped when you attach something else). No "add page" step, no keyword matching — if Chrome hasn't been granted the site yet, it asks once and the model tells you to grant and resend if you declined. Plus explicit tools when you want them: editable Page preview, direct URL fetch as plain text (paste any https URL — or use the selected tab's URL — and Orbit downloads and attaches the page text; scripts never run), an all-tabs digest (one permission prompt, every open tab's text combined into a single bounded reference), visible-tab screenshot attachment with a one-click Analyze now action (the reviewed screenshot is attached and sent with an analysis prompt in a single step; if Chrome refuses a capture — its capture API doesn't accept per-site access — Orbit asks once for optional all-sites access and retries), right-click selection draft, plain-text file attachment, and **image text reading**: attach any PNG/JPEG/WebP/GIF/BMP image, or press "Read text (OCR)" on a screenshot, and Orbit turns it into editable text you review before it is attached. This uses **the model you configured in Settings** — the image is sent to that provider and the reply is transcribed text, so it works best with a vision-capable model and is billed like any other request. If your model cannot do it (no vision, no grant, empty reply), Orbit falls back to the bundled on-device Tesseract engine and tells you which one produced the text. Nothing is attached until you press Attach reference.
- Agent mode (the Agent button; its caret menu also offers Start as task): a supervised browser-use-style operator loop on the live browser — observe (snapshot, screenshot, structured extract), navigate (goto any http(s) URL, back/forward history, switch tabs), act, and verify after every step. Snapshots include DOM text, up to 100 editable fields (with current values and dropdown options), 120 interactive elements (with link destinations), and controls inside shadow DOM. The model proposes max 3 actions per step as fenced orbit-actions JSON and you confirm each state-changing step (with the opt-in Hands-free reading setting, read-only steps run without asking; the per-step approval is a real in-panel dialog, because Chrome side panels silently answer window.confirm with "false"); the executor clicks (with overlay-blocker detection and anti-stale target checks), fills, types, selects, scrolls (element or page), hovers, presses keys (Tab/Escape/arrows always; Enter is allowed and the approval dialog explicitly warns that it can submit the focused form), waits for late content, extracts a structured outline (headings, items, links, tables), takes a screenshot of the visible target page (the image is attached to its next observation for vision-capable models, behind the same per-step approval, and only when the target tab is actually the visible tab of its window), navigates with goto (destination URL shown in the approval dialog, its site access requested, navigation waits for the page to load before re-reading) and back/forward history, and re-snapshots after the page settles. Max 24 steps. Nothing auto-submits: Enter always waits for your approval (with Autopilot off, every action step does).
- Balanced, Analyst, Code and Creative instruction styles.
- Optional temperature, output-token cap, token parameter alias and reasoning effort.
- Provider-hosted web search through Responses on official OpenAI/xAI hosts; returned URL annotations become source links.
- Custom instructions and user-edited memory notes sent with each request. Memory is explicit, not automatically inferred from conversations.
- Endpoint-bound keys persisted locally so setup is not repeated, with trusted-context storage restriction, no telemetry, no Orbit backend, optional per-provider host grants, and deletion/revocation controls.
- Text-size controls, four colour skins (two dark, two light, all AA-checked), WCAG-oriented focus states, and safe DOM rendering with basic heading/code-fence formatting. Raw HTML is displayed as text; remote images and scripts are not rendered.

## What 3.0 adds (OpenDuet integration)

Orbit 3.0 ports the parts of the open-source [OpenDuet](OpenDuet-main) agent platform that survive
the move from a self-hosted Docker stack to a single extension. No backend, database, or background
worker was added. Full detail in [docs/CHANGELOG-3.0.md](docs/CHANGELOG-3.0.md).

- **Snapshot provenance.** Every element ref is bound to the `snapshotId` that produced it; the model may never invent either, and a stale ref is refused with instructions to re-read rather than retry.
- **`computer_read`.** After a form submit or any state-changing click, the operator must read the page and say what it now shows. The claim is checked against the live page text, and one the page does not support is rejected.
- **Masked secret entry.** When a page needs one password or one code, the operator asks for it in a masked dialog. The value goes straight into the field and is never sent to the model, shown in the transcript, or saved.
- **Hand-back pause.** For a sign-in, a phone code, or a CAPTCHA, Orbit hands control to you, waits, and re-reads the page before acting again — every ref it held is stale by then.
- **A bounded workspace.** `computer_write_file` / `read_file` / `list_files` keep small named text files in extension storage (24 files, 20,000 chars each, 120,000 total), written only through the approval gate.
- **Skills.** Six reusable instructions (`fill-a-form`, `extract-data`, `compare-pages`, `verify-a-claim`, `sign-in`, `navigate-and-read`) reachable from **Skills** or by typing `/slug`. A matched skill narrows the tools offered to the model, because a model picks the right tool reliably out of about ten and unreliably out of thirty. A skill adds no capability, an unmatched request keeps every tool, and every action still needs approval.
- **Tap answers.** Reply chips under the newest answer when Orbit asks a closed question.
- **Honest provenance and a concise voice in chat.** An answer read from a reference is cited; one from the model's own knowledge says so and is marked unverified. Ordinary answers are one to three short sentences.

## What 4.0 adds (OpenMausBot port)

Orbit 4.0 takes the parts of the open-source [OpenMausBot](https://github.com/milind-soni/OpenMausBot)
agent app that survive the move from a self-hosted Electron desktop to a single extension. No backend, no
process of its own, no new dependency. Full detail in [docs/CHANGELOG-4.0.md](docs/CHANGELOG-4.0.md);
what was deliberately left behind, and why, in
[docs/modernization/OPENMAUSBOT-RESEARCH.md](docs/modernization/OPENMAUSBOT-RESEARCH.md).

- **A roster of up to 8 personas.** A persona is a name, a role, an accent colour, standing instructions
  and an optional model override. The strip in the sidebar shows them with a presence dot and filters the
  conversation list; the header pill shows who is answering and which model, and opens a panel that
  switches and edits. **A persona never carries a credential** — keys stay bound to the endpoint they were
  saved for, so switching persona cannot move a key to a host you did not choose. `@Name` in the composer
  routes a turn without switching, and is stripped before the model reads it.
- **Approval is a card in the transcript.** The per-step gate used to be a modal that hid the page it was
  asking about. Every ask — an approval, a closed question — is now a message with its choices on it, and
  a settled card keeps its record (`Approved`, `Denied`, `Answered: …`). Stop releases every card the run
  is blocked on; a card whose run died with the last panel is marked `Expired` at boot instead of keeping
  buttons that answer nothing. A modal remains only for the two cases that need one: a masked secret and a
  hand-back. **Needs you** is one list — open cards, tasks waiting on input, routines that came due — in
  the sidebar and above the composer.
- **Agent steps are chips, not prose.** Steps are structured activity rows in a collapsible block, and the
  answer body is a one-line outcome. The replay filter skips assistant rows with no content, so a card or
  a log is never sent back to the provider as an empty turn.
- **Presence that can say "waiting".** `working`, `waiting` and `idle`, derived from the facts the panel
  already has. A run blocked on a question is not shown as working.
- **Four skins as token blocks** — `midnight`, `daylight`, `atelier` (daylight on paper) and `foundry` (a
  dark room with warm light). A skin is a block of custom properties under `[data-skin]`, every text pair
  clears WCAG AA at body size, and switching one is an attribute write.
- **Read aloud** on any finished answer, plus an opt-in auto-read and a voice picker. This uses the speech
  engine Chrome ships: no key, no network, no billing. Markdown is rewritten for speech first — code
  becomes "[code block]" and links keep their destination.
- **Routines** — a prompt that comes back every N minutes, daily, or on weekdays at a time (12 max, a
  15-minute floor). `chrome.alarms` wakes the worker, which marks the routine due and badges the icon; the
  next Orbit surface that opens runs it through the ordinary send path, so it streams, saves and exports
  like a typed message. **Nothing is pretended to have run in the background** — a routine that came due
  while Orbit was closed runs when you next open it.
- **A rebuilt shell**: the composer is one row, the header keeps three controls plus an overflow so the
  persona pill has room at 400 px, and the assistant's answer is prose rather than a boxed quotation.

## Provider presets
| Provider | Base URL | Starting format |
|---|---|---|
| OpenAI | https://api.openai.com/v1 | Chat Completions or Responses |
| xAI | https://api.x.ai/v1 | Responses for hosted search |
| OpenRouter | https://openrouter.ai/api/v1 | Chat Completions |
| Google Gemini | https://generativelanguage.googleapis.com/v1beta/openai | Chat Completions (its compatibility layer ignores the Responses endpoint) |
| Ollama | http://localhost:11434/v1 | Chat Completions |
| Custom | Your trusted HTTPS base URL | Whichever it implements |

Enter an API base, not the provider's chat website and not a URL ending in /chat/completions or /responses. Orbit appends the selected endpoint. Compatibility varies by service, model and account; a successful model list is not proof that generation or optional parameters work.

Only standard Bearer authentication and unauthenticated loopback inference are supported. No Azure deployment mapping, query-string auth, arbitrary custom auth headers, native Anthropic API, tools/function execution or automatic vendor-specific schema translation is included. Google Gemini is reached through its own OpenAI-compatible endpoint (`/v1beta/openai`) with a Bearer key, so it needs no special handling — note that layer documents only Chat Completions and ignores the Responses format, which is why the preset selects Chat Completions and uses the `max_tokens` field name.

For Ollama, pull a text model and start the server. If origin checks reject the extension, configure the server to permit your specific chrome-extension://EXTENSION_ID origin, following the server's documentation. Avoid broadly allowing all origins. The ID is shown at chrome://extensions.

## Search and research
Two independent, optional mechanisms:

Provider-hosted tools: enable Responses format, then pick any of **web search**, **X search** and **code interpreter** in Advanced. These are an opt-in pass-through to provider tools, not standalone Orbit features — the provider runs them on its own infrastructure, not on your computer. Web search works on official OpenAI or xAI hosts; X search (with image understanding enabled) and the code interpreter are offered only on the official xAI Responses endpoint, and Orbit refuses them elsewhere rather than sending a request it can't honour. Tool/model support and costs depend on the provider: a search may be billed per query and the interpreter may be billed per compute-second, without a per-invocation confirmation once enabled. A visible search setting does not prove the provider searched; only actual streamed search events or returned sources provide evidence. Citations are provider-supplied, not independently verified by Orbit. All three are forced off during Agent mode, so a supervised run can't silently start billing you.


## Context, memory and privacy
Page text is not collected at startup or during navigation. With Smart page context enabled, Orbit reads the active page only when a prompt clearly refers to the current page; otherwise click Page and review the preview. On a webpage with selected text, Page captures that selection. Right-click selection opens a draft, never sends automatically. You can edit or remove references before sending.

Provider requests include your message, retained eligible conversation turns, attached references, custom instructions and memory notes. Page URLs can contain secrets; review them. Extraction skips common form/editable/navigation/hidden elements but cannot guarantee redaction. Untrusted references can contain prompt injection.

Orbit declares the `tabs` permission so the all-tabs digest and Agent-mode tab switching can list each open tab's title and URL. That is metadata, not page text: a tab's content is read only after you grant that origin. Tab titles can themselves be sensitive (search terms, document names, mail subjects), and the digest arrives as one combined preview — review it before attaching, because it can gather material from sites you did not mean to include.

Keys live in chrome.storage.local and persist across browser restarts. They are not encrypted vault entries; someone controlling the browser profile or computer can access them. Settings and conversation history are also in chrome.storage.local; the app does not encrypt them. API keys are not intentionally included in exports. Secrets typed into normal messages are ordinary message data.

History saving is controlled by the active provider profile's Save conversations setting. Turning it off removes saved chat data on the next save but keeps this workspace's chats in memory until closed. Memory notes/custom instructions remain saved separately in provider profiles until cleared. Delete all local data clears those as well and revokes optional provider grants; it cannot delete provider-side records.

## Limits and lifecycle
- 100 conversations; application save budget 8 MB (export/delete when reached).
- 60,000-character serialized generation body budget, not an exact token count.
- At most 3 references; text references are capped at 24,000 characters, screenshots at roughly 3.5 MB data URL, and text files under 100 KB.
- **Only your most recent screenshot is sent.** Earlier screenshots stay in the conversation as text but their image data is dropped, so a new capture replaces the old one instead of piling up behind it and being re-billed every turn. Follow-up questions about the screenshot you just took still work.
- Image text reading: images under 6 MB file size; the result is capped at 24,000 characters. The model path has a 120-second limit and needs a vision-capable model plus a granted provider host; the on-device fallback has a 90-second limit, an 8 MB encoded-image cap, English only, and starts once (~1.2 s cold, ~2 s per screenshot on this machine).
- 250,000-character generated output cap and five-minute request timeout.
- Agent mode: at most 8 steps and 3 actions per step, with an approval dialog before each step. A malformed action block gets two free corrective retries before it starts consuming steps. Any navigation — a `read-tab` switch, `goto`, or `nav-history` — ends that step, so refs from the previous page are never reinterpreted against the newly loaded one; `goto` validates plain http(s) URLs without credentials, requests the destination site's access before navigating, and waits up to ~8 s for the page to become readable. Enter appears in the approval dialog with an explicit submit warning. An agent screenshot step attaches at most two captures (~3 MB total) and prunes earlier steps' images, so a run cannot stack captures past the request budget; a capture is refused when the target tab is not the visible tab of its window. The all-tabs digest reads at most 12 tabs into a single 24,000-character reference; a direct URL fetch is capped at 2 MB while downloading.
- Partial answers checkpoint approximately every 1.5 seconds; closed/reloaded requests are interrupted, not resumable. Recent unsaved text can be lost.
- Failed/interrupted assistant turns are not sent on subsequent requests. Related user turns remain.
- Closing the active workspace ends generation. The background service worker does not run generation jobs.
- No automatic retries: Regenerate is a new potentially billable request.
- Concurrent workspaces are blocked, not merged.

## Shortcuts
- Alt+Shift+O: extension action, subject to Chrome shortcut assignment.
- Ctrl+K / Cmd+K: new chat while the workspace is focused.
- Enter: send from the composer; Shift+Enter: newline.
- Escape: native dialog dismissal.

## Troubleshooting
401: re-enter a valid saved key. 403: check account/model permissions and server origin policy. 404: check base URL, model and API format. 429: check quota/billing/rate limits; Orbit does not auto-retry.

Optional parameter errors: clear temperature/reasoning/cap, or switch the Chat token parameter. Not every model supports every field.

Page capture denied: open a normal webpage and click the Orbit toolbar icon before capture. Internal Chrome pages and other restricted pages cannot be read. A full workspace tab cannot capture a different tab merely because it is open; use the side panel alongside that webpage.

Another workspace open: close the other Orbit tab/panel and click Try again. Expand hands off ownership rather than allowing two writers.

Custom network failure: verify HTTPS, host grant, endpoint path and server availability. Redirects are intentionally rejected. Local endpoints support localhost and 127.0.0.1 HTTP. Custom origin/CORS policy remains the server's responsibility.

## Developer checks
Node 20.11+ and Python 3 (for the native bridge tests) recommended; no npm dependencies and no build toolchain needed beyond node file copies.

`npm run verify:chrome` drives the real extension in a real headless Chrome over the DevTools
protocol (`Extensions.loadUnpacked`) and writes screenshots plus pass/fail checks — boot, layout at
400/720/1280 px, every composer control visible, honest capture refusal without a host grant, a real
capture, and local OCR of that capture. It needs a local Chrome (or `CHROME_PATH`), uses a throwaway
profile outside the repo, and never touches your signed-in browser.

    npm test
    npm run check

`npm test` first runs scripts/build.mjs, which copies src/*.js and src/manifest.json into dist/. index.html and styles.css exist only in dist and are edited there directly. If you edit src, run the build (or npm test) before reloading the extension. On Linux, substitute `python3` if your distribution has no `python` alias.

See docs/RESEARCH.md, SECURITY.md, TEST-RESULTS.md and MANUAL-QA.md. No browser screenshots, live paid API test or security certification is claimed.
