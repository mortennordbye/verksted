# Architecture

Moved from `CLAUDE.md`. Read it before you change code you do not know yet.

Single container, three parts (see SPEC.md for the full picture):

- Backend: Node 24 + TypeScript + Fastify. REST under `/api`, a websocket bridging
  xterm.js to `tmux attach` via node-pty, static serving of the built frontend.
- Frontend: Vite + React + TypeScript + Tailwind v4 + @xterm/xterm. Three screens:
  hub, project, session, and since then Today, the inbox, the assistant, the documents
  and settings. `design/mock.html` was the first design reference; the palette has since
  moved to nordbye.it's (see `theme.css`), so it is a reference for layout, not colour.
- Runtime: tmux + agent CLIs (claude, agy, codex) + gh/git. One tmux session per
  agent session; everything stateful lives under `/data` (the PVC).

No database: repos are directories under `REPOS_DIR`, `tmux ls` is the session
liveness truth, session metadata is one JSON file per session in `SESSIONS_DIR`.

## Directory layout

The files worth knowing first, not every file.

```
shared/api.ts         # wire types shared by backend and frontend (types only)
runtime/              # shipped into the image, not part of the build
├── SANDBOX.md        # what a session must know about its own environment
├── vk-say.py         # text -> speech worker the backend talks to (tts.ts)
├── vk                # `vk doctor` — the live version of the same thing
├── vk-guard          # PreToolUse hook of an unattended run: deny, never ask
├── vk-signoff        # asks a run that finished without a verdict for one
└── maintainer/       # the maintainer's stage prompts (scout.md, …)
backend/src/
├── index.ts          # bootstrap: env, fastify, routes, static serving
├── maintainer.ts     # a stage's prompt: shipped text + the repo's own contract
├── usage.ts          # what a session cost in tokens, read from its transcript
├── plan.ts           # what is left of the subscription, read from the account
├── claude-home.ts    # where claude keeps transcripts; no imports, so anyone may use it
├── sandbox-doc.ts    # points each agent's global memory file at SANDBOX.md
├── tts.ts            # the assistant's voice: one warm Kokoro worker on the pod
├── env.ts            # validated env, fail fast
├── paths.ts          # path-scoping helper — the security surface
├── origin.ts         # the Origin and Host checks: CSRF and DNS rebinding, with no auth
├── exec.ts           # execFile with secrets redacted from what an error carries
├── chat.ts           # a session read back out of the transcript it writes
├── tui-prompt.ts     # the one scrape: what dialog the pane is drawing
├── tmux.ts           # execFile wrappers around tmux
├── sessions-store.ts # session metadata JSON + tmux liveness
├── session-launch.ts # starting a session, and bringing them back after a restart
├── session-reaper.ts # ending bare shells, and archiving old history
├── projects-store.ts # the repos on the volume, as the hub sees them
├── schedules-store.ts# recurring prompts: one JSON file per schedule
├── scheduler.ts      # cron timers -> unattended sessions
├── assistant-jobs.ts # the assistant's own nightly work: journal, triage, catalogue
├── events.ts         # one watcher -> every client: what the UI used to poll for
├── sweeper.ts        # the job that writes what reads used to: ends, measurements
├── serial.ts         # one chain per key, for read-modify-write over one file
├── assistant.ts      # the assistant and its council: threads, meetings, unattended runs
├── assistant-turn.ts # one turn of the CLI: spawn, stream, time out, end the tree
├── assistant-policy.ts# a speaker's argv and env: built-ins, rules, MCP config
├── assistant-meeting.ts# a meeting as words: the convene line, who it names, the briefings
├── assistant-taint.ts# what a turn has read closes what it may do next (A-01)
├── git.ts            # every git the backend runs, with hooks and textconv off
├── gh.ts             # the gh CLI, and what its errors mean
├── settings-store.ts # agent credentials on the volume, and what reaches a session
├── routes/           # one file per area: projects, sessions, files, feed, github, …
└── ws/               # attach.ts (node-pty <-> tmux attach), browser.ts (the pane)
backend/test/         # vitest; the path-traversal suite is the one that matters
frontend/src/
├── screens/          # Today, Hub (the bench), Project, Session, Chat (assistant +
│                     #   council), Inbox, Docs, Settings, Share
├── components/       # Terminal, FileTree, FileViewer, TopBar, StatusChip, …
│   ├── ui/           # Button, Field, SegTabs, Notice, Toast, Overlay: build on these
│   ├── settings/     # one file per settings panel
│   ├── terminal/     # the terminal's keys sheet, sign-in bar, and screen reads
│   └── chat/         # the session-as-conversation view: turns, chips, cards
├── api.ts            # fetch helpers + usePoll
├── events.ts         # the shared EventSource usePoll takes its data from
├── useUrlOverlay.ts  # an overlay whose being open is a search param
└── theme.css         # the palette as Tailwind v4 @theme, and the `caps`, `tap` utilities
e2e/                  # `make e2e` only: the built app in a real chromium
```

## Key patterns

- Session id == tmux session name (`vk-<project>-<seq>`); the id is the join key
  between metadata JSON, tmux, and the websocket route.
- Frontend data fetching is plain `fetch` + the `usePoll` hook in `frontend/src/api.ts`
  — no query library. The session and project lists are pushed rather than polled:
  `GET /api/events` is an SSE stream fed by one server-side watcher
  (`backend/src/events.ts`), and `usePoll` upgrades to it for the paths it serves,
  falling back to its own interval whenever the stream is not healthy. Call sites
  do not choose; add a streamed path in both `events.ts` files or not at all.
- `usePoll` paints a path's last answer first (kept in memory and in
  `localStorage`, keyed by build) and refetches behind it. Anything that copies
  its `data` into local state once, like a form draft, waits for `fresh`, or it
  adopts last visit's answer and never sees the new one. Loading states use
  `components/Skeleton.tsx`, not "loading…" text.
- UI styling comes from the mock's palette in `theme.css` (`bg-surface`, `text-muted`,
  `border-line`, agent colors `claude`/`antigravity`/`codex`); mono font for anything
  terminal-ish, sans for prose.
- UI primitives live in `frontend/src/components/ui/`: `Button` (and `buttonClass` for
  links), `Input`/`Textarea`/`Select` (a `label` is required), `SegTabs`, `Notice`,
  `Overlay` (every modal, on Radix Dialog) and `toast`/`offerUndo`. Build on them rather
  than pasting class strings. The chat's remaining hand-drawn controls are icon buttons,
  pills and chips, which have no primitive yet; a user message is `chat/UserBubble`.
