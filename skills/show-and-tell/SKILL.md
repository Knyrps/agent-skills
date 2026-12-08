---
name: show-and-tell
description: "Two-way pointing channel with the user on a live web page in a shared browser. You show things (highlights, labels, gesture illustrations like tap/swipe/drag) and the user shows you things (marks with notes, recorded clicks and gestures, messages) from a side panel. On top: guided tours with Next/Back and recorded review videos (MP4 with captions, chapters, cards). Use for 'show me', 'where is…', 'look at what I marked/sent/recorded', walkthroughs, demos, demonstrating code changes and customer review videos."
---

# show-and-tell

A Chrome for Testing window that you and the user share. You point at things in the page; the user points
back through the **show-and-tell side panel** (Annotate, Record, message). No tour is needed for either.
Guided tours and videos are optional layers on top. The panel is browser UI and never in page screenshots.

`<skill>` below is this skill's directory (the folder with this SKILL.md). Commands work in any shell.

## Pieces

- **Browser**: Chrome for Testing on its own profile, CDP `127.0.0.1:9334`, extension preloaded.
  `start_browser` launches it (idempotent) and opens the panel; it outlives the session.
- **show-and-tell MCP**: `start_browser`, `status`, `highlight`, `clear_highlights`, `hide_overlays`, `get_queue`,
  `wait_for_action`, `say`, `tabs`, `request_demo`, `throttle`, `emulate_device`, `pause`, `resume`, `inspect_paused`, `set_step`,
  `load_tour`, `goto_step`, `end_tour`, `record_tour`,
  `stop_recording`. Each also exists as a CLI: `node "<skill>/bridge" <start|status|highlight <css> [--label t]
  [--gesture g] [--direction d] [--to css] [--url u] [--style s] [--keep]|clear|hide|show|queue [--recent]|wait|cancel|
  say --session <id> <text|->|request <prompt>|throttle <preset|off> [--cpu n]|device <phone|small-phone|tablet|off> [--width n] [--height n]|step <label>|tour <file>|goto <n>|end|
  record <file> [--name n] [--size s]|record-stop|record-cancel|
  pause <request <url> [--hold [--after-input]]|dom <css> [--change c]|line <code> [--condition e]|event <name>|now|list|remove <id|all>>
  [--keep] [--session <id>]|resume [--step over|into|out] [--what page|requests] [--remove]
  [--reload again|skip|remove]|inspect [expression] [--frame n]>`.
- **`browser_*` tools** of the same MCP (Playwright MCP, attached to this browser) drive the page when you
  need more than `highlight` can do: `browser_snapshot`, `browser_click`, `browser_type`,
  `browser_evaluate`, `browser_navigate`, … They start the browser if needed and act in the app tab, never
  the panel. A separate plain `playwright` server, if the host has one, is your private browser the
  user does not see; use it only for work the user should not watch.

## Your own tab

Several agent sessions can share the browser. Each works in its own tab, grouped and named after it
(`status` → `you`, e.g. "app 2" when another session runs in the same folder). Everything you do (`browser_*`,
highlights, tours, `request_demo`, videos) happens in that tab; there is no switching to other tabs
(`browser_tabs` is not offered). A tab opened from yours (a link with `target="_blank"`, `window.open`, a
popup window; by your click, the user or the page, or the user's **+** in the panel) joins your tabs, and your next result says so ("a new tab
opened … (tab 123)"). Your calls stay on your working tab until you switch, so a running sequence of calls is
never moved; decide whether the new tab matters:
- `tabs()` lists your tabs; `tabs({ action: "select", id })` makes one the working tab; select the earlier id
  to go back.
- A flow that opens a popup on purpose: click, then `tabs({ action: "waitForNew", select: true })` (it finds a
  tab your last call opened even if it appeared before), act there, then select the original tab again.
- If your working tab closes, your next browser call fails until you select another tab.
- Tours and videos: `{ waitForTab: ms }` after the action that opens a tab moves the tour there; `{ backToTab:
  "previous" | "home", close?: true }` returns. A video follows along and shows a tab chip with the page's title at
  the top; a video step that opens a tab without `waitForTab` ends with `videoError`. Showing something brings your tab to the front. What the user sends while
your tab is in front comes to you. Only one tour and one video run at a time: if another session's is
running, you get a busy error; wait or tell the user.

## Slow network and CPU

`throttle({ preset, cpu })` slows your tab like DevTools. Network: `fast-4g`, `slow-4g`, `3g`, `offline`, or
`downloadKbps`/`uploadKbps`/`latencyMs`. CPU: a slowdown factor (`4`, `6`, up to 20; `1` ends it). Each is set
on its own; `preset: "off"` without `cpu` resets both. Use it to show or check loading states, spinners,
offline handling and slow devices. It stays on until off (the panel shows it, and the user can turn it off),
so turn it off when you are done. In tours and videos a step's `network` and `cpu` fields do the same from
that step on; they end with the tour or video.

## Phone, tablet and other widths

`emulate_device({ preset })` shows your tab as on a `phone` (390 wide), `small-phone` (360) or `tablet` (820),
with touch support and a mobile user agent, like the device toolbar in DevTools; `{ width, height?, scale? }`
alone is a plain tab of that size. Only your tab changes, never the user's window or the panel
(`browser_resize` is not offered for that reason). It stays on across navigations until `preset: "off"`, so
for several sizes call it again on the same tab: no new tabs, no reload, and do not build an iframe for it.
- The result's `viewport` is what the page now measures. The layout follows at once; a page that decides on
  the server or at start-up whether it is on a phone needs a reload (`browser_navigate` to the same URL).
- `cutOff` in the result means the size is larger than the tab's place in the window: you see and reach all
  of it, the user only the top left part. Say so when you show them something outside it.
- The panel shows "Shown as a device" with a Turn off button; turn it off yourself when you are done.

## Pausing the page

`pause({ on, … })` stops your tab at a chosen moment, like a breakpoint in DevTools, so you or the user can
look at a state that normally passes too fast: a spinner, a skeleton, a half-filled form, a value on its way
through a function. Use it instead of changing the page for that (overriding `fetch` in `browser_evaluate`,
`debugger` statements, sleeps).

- **Hold a request, page keeps running**: `pause({ on: "request", url: "/api/items", hold: true })`. Requests
  whose URL contains `url` wait; the page shows its loading state, and `browser_*`, `highlight` and
  screenshots work as usual. This is the one for showing or checking loading states.
  A hold catches the first matching request, also the one the page sends by itself while it loads. For the
  state after an action (switching a variant, sorting, submitting): let the page load first and set the hold
  then, or add `afterInput: true`, which lets the page's own requests pass and holds only one that follows a
  click, tap or key press. The `requestHeld` action says which you got (`when.followsInput`, and its `hint`):
  when no input came before it, it is the page's first load, so release it with `resume` and act then.
- **Stop the page's JavaScript** (everything freezes, nothing repaints):
  - `on: "request", url`: at the `fetch` or XHR call that sends a matching request (`url: ""` = any).
  - `on: "line", text`: at the line where this code occurs in the loaded scripts, e.g. `text:
    "renderResults(data"`. If it occurs several times you get the `matches`; pick with `url` and `line`.
    `condition` pauses only when that expression is true there.
  - `on: "dom", selector, change?`: when the element changes (`content`, `attributes`, `removed`; default
    content or attributes). Elements inside a shadow root cannot be watched.
  - `on: "event", event`: at the page's first listener of `click`, `submit`, `input`, ….
  - `on: "now"`: at once.
- A point is removed after its first pause; `once: false` keeps it. `pause()` lists what is set,
  `pause({ remove: id | "all" })` removes.

While the page is paused:

- `browser_*` and `highlight` fail at once and say where it stopped; they cannot act on a paused page. A
  `browser_*` call that itself triggers the pause returns "The page paused during …" with the place. A pause
  the user or the page triggered arrives as a `paused` action.
- `inspect_paused()` returns the call stack and the variables of the function it stopped in;
  `inspect_paused({ expression, frame? })` reads one value. It is read-only: an expression that would change
  something is refused.
- `resume()` lets the page run and held requests go. `resume({ step: "over" | "into" | "out" })` runs to the
  next line and pauses again; `resume({ what: "requests" | "page" })` releases only one of the two.
- At a pause point (`paused.point` names it: `id`, `label`, `kept`) there is more than running on:
  - `resume({ remove: true })` runs on and removes a kept point.
  - `resume({ reload: "again" })` loads the page again and pauses at the same point once more, also when it
    was a once point that is already used up. The result is the new pause, or `running: true` when the page
    only gets there after an action (a click, …).
  - `resume({ reload: "skip" })` loads the page again and lets the point's next hit pass; it pauses at the
    one after.
  - `resume({ reload: "remove" })` loads the page again without the point.

  Use `reload` to see the same moment again; do not `browser_navigate` a paused page for that.

Do not tell the user what they see before you know it: a hold or pause point being set is not yet a held or
paused page, and which state shows depends on the moment it was caught. Say it after the `requestHeld` or
`paused` action, and after a look at the page when you can take one. If something you said in the panel
turns out wrong, correct it with `say` there, not only in your chat.

The panel shows the user "Page paused" or "Holding requests" with a **Resume** / **Release** button, so they
can end it themselves; at a pause point the Resume button has a menu with the same choices as above. You
then get a `resumed` action whose `note` says what they chose (reloaded, point removed, …); after "again" a
`paused` action follows when the page stops there. Say in chat or with `say` what they are looking at
while it is paused, and resume when you are done. A pause also ends when the tab loads another page or
closes, and when your session ends. Pause points work in your own tabs, on allowed hosts.

## When the user acts in your tab

The user can click, type and navigate in your tab while you work. What they did since your last call comes
first in your next show-and-tell result (`userActivity` in JSON results, a leading note on `browser_*`
results), e.g. `14:02:11 clicked button "Sortieren" (#sort)`. Your own `browser_*` input is never listed.
When it is there: re-read the page (`browser_snapshot`) before using earlier refs, and take the user's
changes into account instead of undoing them; ask if their intent is unclear.

## Working where the user watches

The user follows the shared browser; the panel shows each `browser_*` call ("clicking …", "requesting
data through the page"). Keep it followable:
- Showing or reproducing something: use the visible UI (navigate, click, type), so the page shows it.
- Reading a lot of data (logs, lists, JSON): calling the app's own API with `fetch` inside
  `browser_evaluate` is fine and uses the user's session, but nothing changes on screen. Say so in chat first
  ("I'm reading the logs through Grafana's API in your tab").
- Keep such requests small (short time ranges, `limit`): a call that runs longer than about a minute is
  cut off by the MCP client. Split long ranges instead of retrying the same query.

## Guardrail: allowed hosts

The shared browser holds the user's sign-ins, so every tool here (pointing, tours, videos and `browser_*`)
works only on allowed hosts. This machine is always allowed: `localhost`, loopback addresses and names the
hosts file maps to loopback. Any other host, even a private one on another network, is asked in the side
panel when you first use it ("No", "This session", "Always"); the call waits up to 2 minutes for the answer.
- `Not allowed: the user did not allow …`: respect it; don't retry or look for a way around.
- `… did not answer …`: tell the user in one line that the panel is asking, then retry once.
- `Not allowed: the page is now on …`: a redirect or a link took the page to a host the user has not
  allowed, so the call's result is withheld. Go back or open an allowed page; say so if the user wanted it.
- A snapshot that says `content withheld` at an iframe: the page embeds a site that is not allowed. You
  cannot read or use what is inside; tell the user if the task needs it.
- Only the user's click in the panel allows a host. No file does, so do not edit config files for it.

## The watcher: hearing the user

The user can send at any time. You hear it through a **watcher**, a background shell job.

- `start_browser`, `status` and every tool that drives the browser return `watcher`. If `running` is false,
  start `watcher.command` at once as a background job (shell tool, background option) and do not wait on it.
- When it completes it carries `{"actions": [...]}`: handle them (next section), then start the watcher again.
  A completion with `timeout` or `cancelled` and no actions: start it again and say nothing.
- Keep it running while you chat; never cancel it to answer a chat message.
- The panel sends to the session whose tab is in front (else the one that drove the browser last) and
  shows "<session> is listening".
- No background jobs in this harness: when the user says they sent, marked or recorded something, call
  `get_queue` (`recent: true` also returns the last hour's delivered items).

## Show the user something

`highlight({ selector, text?, label?, gesture?, direction?, to?, url?, style?, keep? })`:

- `url` opens that page in the app tab first; no Playwright needed. Check `found: false` before talking.
- `label`: a short callout. `style`: `outline` (default), `spotlight` (dims the rest), `none` (no box).
- `gesture` loops an illustration on the element; it is never performed. Touch: `tap`, `double-tap`,
  `long-press`, `swipe`, `pinch`. Mouse: `click`, `double-click`, `right-click`, `hover`, `drag`, `scroll`.
  `direction`: left/right/up/down (swipe, drag, scroll), in/out (pinch). `to`: CSS of a swipe/drag end.
- `keep: true` adds to the current highlights; otherwise they are replaced. `clear_highlights` removes them.
- Prefer stable selectors (id, `data-testid`, aria) plus `text`. Explain in chat in 1–3 sentences.

## What the user sends

Every item in `actions` has a `type` (and `step` while a tour runs).

**Answer in both places, always.** Every message, mark or recording the user sends from the panel gets the same
answer twice:

1. In the panel with `say({ text })` (Markdown; shell-only hosts: `node "<skill>/bridge" say --session <id> -`
   with the text on stdin, the id is in the watcher command). The panel shows "Thinking…" until you do.
2. In your own chat, in exactly this format:

   ```
   user question: <what the user sent, quoted or briefly summarised for marks and recordings>
   ---
   <your answer>
   ```

Never answer only one of the two. Questions asked in your chat are answered in your chat only.

- `question`: a message (`text`).
- `annotation`: the user marked the page ("Annotate": a click marks an element, dragging draws) and wrote
  `text`. You get an inline image only you see: the user's numbered, coloured marks and notes plus dashed
  outlines labelled `1a`, `1b`… around the elements each mark refers to. `annotations[]` is the legend: `n`,
  `kind` (element/rect/arrow/pen), `color`, `rect`, arrow `from`/`to`, `note`, `elements[]` (`label`,
  `selectors`, `tag`, `text`, `rect`). Coordinates are document coordinates; `imageArea` is what the image
  shows. Refer to marks by number or colour and element text, never by the 1a labels. `imagePath` is the
  user's own version.
- `recording`: the user demonstrated something ("Record", or your `request_demo`, then with `requestId`
  and `prompt`). `recording.steps` follows Chrome DevTools Recorder's format (`navigate`, `click` with
  `button: "secondary"` and `modifiers`, `doubleClick`, `change`, `keyDown`, `scroll`) plus `longPress`,
  `swipe` and `urlChange`; element steps carry `selectors`, `tag`, `text`. `text` is the user's comment.
  A recording follows tabs and popup windows opened from the recorded tab: then `recording.tabs` is their count,
  every step has `tab` (1 = where it started), and `newTab { tab, openedBy, url, popup? }`, `switchTab { tab }` and
  `closeTab { tab }` mark the changes; in a tour, `waitForTab`/`backToTab` replay them.
  `demoDeclined`: the user discarded your request.
- Tour and video events: `next`/`back`, `agentStep`, `stepError`, `tourEnd`, `videoReady`, `videoError`,
  `videoDiscarded` (sections below).
- Pause events (see "Pausing the page"): `paused` (`reason`, `where`, `fn`, `frames`, `point` when a pause
  point caused it), `requestHeld` (`count`, `urls`, `when { pageAgeMs, pageState, followsInput, inputBy }`), `resumed` (`by: "user"` from the panel, with a `note`
  saying what they chose, or `"navigation"` when a new page replaced the paused one).

`request_demo({ prompt })` asks the user to show you something; the panel starts recording for them.

## Guided tour

1. **Plan** the steps in chat: title and what each shows, one idea per step.
2. **Script** `{ steps: [{ title, explanation, url?, actions?, highlights?, agent? }] }`:
   - `explanation`: 2–5 sentences, shown in the panel.
   - `url`: navigate first. Back replays from the nearest earlier step with a `url`, so give every step
     that changes page state a reachable `url`.
   - `actions`: `{click|fill|waitFor|hover|doubleClick|rightClick|longPress|swipe|drag|scroll: css, text?,
     value?, to?, direction?, ms?}`, `{scrollBy: px, in?: css}`, `{press: key, on?: css}`, `{wait: ms}`.
   - `highlights`: as `highlight()`; the first replaces, the rest are added.
   - `agent: true` only for steps you must do by hand: act, `set_step("n/N – title")`, highlight, explain,
     then `goto_step(n+1)` when `next` arrives.
   Verify selectors first (`browser_evaluate`); a missing one becomes `stepError`.
3. **Start**: `start_browser` (start the watcher), check `bridge.panelOpen`, then `load_tour({ tour })` and
   tell the user in one line that the tour runs in the panel.
4. **React**: `stepError` → fix the step, `load_tour` with `start: step`. `tourEnd` → `end_tour` and a short
   summary. Questions and marks during a tour refer to the current `step`.

## Demonstrating code changes

1. **Scope**: uncommitted changes (`git diff HEAD`), else the branch against its base. Unclear: ask.
2. **Map** every changed file to the screen and element where its effect shows; changes without a visible
   effect go into one closing summary step.
3. **App**: if it is not reachable, start its dev server from the project's scripts as a background job.
Then one tour step per visible change, in the app's natural order.

## Review video

`record_tour({ tour, name?, size?, pace?, captions?, cards?, zoom?, hidpi?, out? })` plays a scripted tour by itself and
records the tab as MP4 with captions, chapter labels, progress bar, intro/section/outro cards, a drawn
cursor or finger for every action, a `.vtt` and a chapter list. It returns at once; the watcher then gets
`videoReady { path, vtt, chapters, durationMs, … }` or `videoError { step, error }`. Read
`references/video.md` before writing a video tour.

## Evidence screenshots

Call `hide_overlays(true)` before a screenshot that should show the plain page, `hide_overlays(false)` after.

## Troubleshooting

- `extensionConnected: false`: `start_browser` again; the extension reconnects within ~15 s and replays
  what the user sent meanwhile.
- `bridge not running`: the MCP is not attached; the CLI (`start`, `wait`) works on its own.
- A `browser_*` call says the browser is closed: it reconnects once by itself; if it still fails,
  `start_browser` and retry.
- `The page is paused: …`: a pause point of yours stopped it; `inspect_paused` if you want to look, then `resume`.
- One browser serves one tour or video at a time. If `status` shows a step you did not set, another
  session is using it: ask the user first.
- Chrome for Testing missing: `npx playwright install chromium`, or set `DEMO_BROWSER_PATH`.
