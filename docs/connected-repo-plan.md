# Connected GitHub Repo + Deterministic Visual Edits

> **Status:** approved plan, not yet implemented.
> Feeds `specs/` then `plans/` per the pipeline in `docs/brainstorm.md`.

## Context

pAInt today edits styles visually, records them in a changelog, and hands that
changelog to an **AI** (Claude CLI) which guesses which source files to edit.
The goal is the opposite: the visual edit should map **deterministically** to
a source-code edit, with **no AI in the apply path** — then commit to a branch
chosen at setup, with a button to open a PR. Like Claude Code's attached-repo
model. It must keep working on localhost, and later support staging/preview URLs.

**Why now:** the AI path is already switched off. `PanelTabs.tsx:26` has
`// { id: 'claude', label: 'Claude' },` commented out — the Claude tab does not
render, though `'claude'` still lives in the `activeRightTab` union
(`uiSlice.ts:41`). This feature fills the gap that left, it does not replace a
working feature.

**Fixed decisions:** plugin-based source mapping · local checkout + local git ·
Tailwind class rewrite · GitHub App + OAuth · localhost first, staging second.

---

## Findings that shape the design

**1. `SourceInfo` is fully plumbed but permanently `null`.** The type
(`types/claude.ts:115-121`) carries exactly what we need — `fileName`,
`lineNumber`, `columnNumber`, `componentName`, `componentChain` — and flows
through `types/messages.ts:23` → `elementSlice.ts:57` → `useChangeTracker.ts:391`
→ `ElementSnapshot.sourceInfo` → `ChangesPanel.tsx:487`. **Reuse this pipe; do
not build a new one.** Only the producer is missing.

**2. The one existing producer is dead code — for two independent reasons.**
`getReactSourceInfo()` at `api/proxy/[[...path]]/route.ts:352-402` walks React
fibers for `_debugSource` and returns `null` without it (`:395`). It fails
because (a) **React 19 removed `_debugSource`**, and (b) it lives only in the
reverse-proxy inspector, and that mode **strips every `<script>` tag**
(`route.ts:1774-1789`) — so React never hydrates, no `__reactFiber$` key exists,
and the function cannot even start. `public/dev-editor-inspector.js` — the
canonical script used by the default SW mode and by bridge mode — has **zero**
occurrences of `sourceInfo`. A build-time plugin is the only viable producer.

**3. Tailwind support in the repo is colors-only.** All four exports of
`tailwindClassParser.ts` (`parseTailwindColorClasses`, `resolveTokenToVariable`,
`buildTailwindClassMap`, `TailwindColorClass`) and all of
`api/project-scan/tailwind-config/route.ts` (`extractTailwindColors`,
`parseColorBlock`) handle color only. **No spacing scale, no font-size scale, no
value→token resolver for anything else.** The config reader is also **v3-only**
— `CONFIG_FILES` (`:10-15`) lists only `tailwind.config.{ts,js,mjs,cjs}`, and
its docblock says "Tailwind v3". Tailwind v4's CSS `@theme` blocks are
unsupported, and pAInt itself runs Tailwind 4.2.1. The rewrite engine is
~90% net-new.

**4. Zero git/GitHub code and zero credential storage exist today.** The
project's entire auth posture is "inherit the user's machine". A GitHub token
is **the first secret this codebase will ever hold**, and `git push` is its
first deliberate outbound connection from the privileged server.

**5. Every handler is duplicated** between `src/app/api/**/route.ts` and
`src/bridge/api-handlers.ts`; `validateProjectRoot` exists in 3 copies
(`lib/validatePath.ts:11-40`, `api/claude/apply/route.ts:14-43`,
`api/project/scan/route.ts:16`). New endpoints land twice unless shared logic
goes in `src/lib/`.

---

## Architecture

```
USER'S PROJECT                          pAInt
──────────────                          ─────
@antigenic-oss/paint-plugin
  stamps data-paint-source
  = "src/app/page.tsx:42:7"
        │
        ▼ (build)
  <h1 data-paint-source="…"
      class="text-2xl p-4">
        │
        ▼ (HTTP, via SW proxy)
                          inspector reads the attribute
                          → populates EXISTING SourceInfo
                                    │
                                    ▼
                          StyleChange + ElementSnapshot + SourceInfo
                                    │
                                    ▼
                          tailwindRewriter  ← tailwind tokens (v3 + v4)
                            exact file:line:col → class edit
                            p-4 → p-6   |   FAIL LOUDLY
                                    │
                                    ▼
                          local checkout on disk  → dev server hot-reloads
                                    │
                          git add/commit/push (lib/git.ts)
                                    │
                          GitHub App token → Create PR
```

**Non-negotiable principle:** when the rewriter cannot determine the edit with
certainty, it **refuses and reports**, never guesses. Determinism is the entire
value proposition; a silent wrong edit is worse than the AI path it replaces.

---

## Phase 1 — localhost targets

### 1. The source-mapping plugin

New package `packages/paint-plugin/` in this repo, published as
`@antigenic-oss/paint-plugin`. Stamps `data-paint-source="<relpath>:<line>:<col>"`
on every JSX host element (lowercase tag names only — not component elements).

- Ship a **Babel plugin** (`@babel/plugin-syntax-jsx`, visit `JSXOpeningElement`,
  push a `JSXAttribute` using `state.file.opts.filename` made relative to root).
- Ship a **Vite plugin** wrapper (trivial — Vite projects are the easy case).
- Gate on `process.env.NODE_ENV !== 'production'` **by default**, with an opt-in
  `enableInProduction` flag needed later for Phase 2 staging builds.
- Also stamp `data-paint-component="<ComponentName>"` from the enclosing
  function/class name, to fill `SourceInfo.componentName` without fiber access.

**Honest cost — decide before building.** Next.js 15/16 compiles with SWC and
Turbopack. **Adding a Babel plugin forces a Next project off SWC and breaks
`--turbopack`**, which is a significant regression in the user's own dev loop.
Options, in order of preference:
  a. Write an **SWC wasm plugin** — keeps Turbopack, but SWC plugin ABI is
     pinned to the exact `@swc/core` version Next ships, so it breaks on Next
     upgrades and needs a compatibility matrix.
  b. Ship Babel and accept the Turbopack loss (simplest to build, worst DX).
  c. Ship Vite + Babel first, add SWC once the rest of the loop is proven.
Recommend (c): prove the pipeline end to end before paying the SWC ABI tax.

### 2. Reading the stamp back

In `public/dev-editor-inspector.js` (the canonical script — **not** the
reverse-proxy copy, which can never work): in `selectElement()`, read
`el.closest('[data-paint-source]')`, parse `file:line:col`, and populate the
existing `sourceInfo` field on the `ELEMENT_SELECTED` payload. Walk up to the
nearest stamped ancestor so unstamped wrapper nodes still resolve.

Delete or hard-deprecate `getReactSourceInfo()` at
`api/proxy/[[...path]]/route.ts:352-402` — it cannot function.

**Unstamped elements** (from `node_modules`, portals, runtime-created): the
inspector reports `sourceInfo: null`, and the UI must show the element as
**not editable to code** with the reason. No fallback guessing.

### 3. The Tailwind rewrite engine — `src/lib/tailwindRewriter.ts`

The core new logic. Pure functions, no I/O, so it is unit-testable.

**Input:** `StyleChange` + `ElementSnapshot` + `SourceInfo` + resolved token
scales. **Output:** either an exact `{file, line, oldClassName, newClassName}`
edit, or a typed refusal.

- **Property → class-prefix table** — a new map covering spacing (`p`, `px`,
  `mt`, `gap`…), sizing (`w`, `h`, `max-w`…), typography (`text`, `font`,
  `leading`, `tracking`), border (`rounded`, `border`), flex/grid, and color
  (delegate to the existing `tailwindClassParser.ts` maps, which already do
  colors correctly).
- **Value → token resolution**: exact token when the value matches the scale
  (16px → `4` on the default 0.25rem scale), otherwise arbitrary `p-[26px]`.
  Needs a **token-scale reader supporting both Tailwind v3 and v4** — extend
  `api/project-scan/tailwind-config/route.ts` beyond its v3 colors-only
  parsing to also read v4 `@theme` CSS blocks, and to extract spacing/sizing/
  font scales, not just colors.
- **Breakpoint prefix**: reuse the existing mapping in `promptBuilder.ts:13-82`
  — mobile→bare, tablet→`md:`, desktop→`lg:`. **Fix the live bug while here:**
  `promptBuilder.ts:15` tests `cssStrategy?.includes('tailwind')` lowercase but
  `projectScanner.ts:219` pushes `'Tailwind'` capitalized, so that branch never
  fires today.
- **Editing the JSX**: parse the single target file with Babel's parser, find
  the `JSXOpeningElement` at the stamped line/col, and rewrite the `className`
  **string literal**. AST, not regex — regex on JSX will corrupt files.
- **Conflict handling**: removing `p-4` when adding `p-6` requires knowing which
  existing classes the new one supersedes — encode this in the prefix table.

**Refuse loudly (do not guess) when:**
- `className` is not a plain string literal (template literal, `clsx(...)`,
  `cn(...)`, a variable, spread props). This is **very common in real Tailwind
  codebases** and will be the single biggest source of refusals — surface a
  clear "edit this by hand" message with the file:line.
- The stamped node's class list already contains a conflicting arbitrary value.
- The file on disk no longer matches the stamp (stale build).
- The property has no Tailwind equivalent.

### 4. Git layer — `src/lib/git.ts`

Model directly on `lib/claude-bin.ts:99-138` `spawnClaude()`: argv array,
`{cwd, timeout}`, SIGKILL on timeout, **never a shell string** (Architecture
rule 8). Functions: `listBranches`, `createBranch`, `checkoutBranch`,
`stageFiles`, `commit`, `push`, `status`.

**Branch-name validation is mandatory** — `git` reads a leading `-` as a flag
even without a shell. Follow the existing precedent at
`bridge/api-handlers.ts:729-734` (`/^[a-f0-9-]+$/i` for sessionId); use
`/^(?!-)[A-Za-z0-9._\/-]{1,200}$/` plus a `git check-ref-format` call.

Handle and surface, never swallow: dirty working tree, merge conflict, push
rejected (non-fast-forward), detached HEAD, no remote, no upstream.

### 5. GitHub App + OAuth

- Register a GitHub App (scopes: Contents read/write, Pull requests read/write,
  Metadata read). New routes `api/github/auth/route.ts` and
  `api/github/callback/route.ts`.
- **Token storage: `~/.paint/credentials.json`, written with `{ mode: 0o600 }`.**
  Never `localStorage` — the proxy injects and strips scripts from arbitrary
  target pages, so anything in `localStorage` is reachable. Note
  `bin/paint.js:298-299` writes state with default perms today; the credentials
  writer must set mode explicitly.
- **Push auth:** use a short-lived installation token in an
  `http.extraheader` arg passed per-command, rather than writing the token into
  the remote URL (which would persist it in `.git/config` and in reflog).
- **Deployed-on-Vercel case:** git operations are bridge-only. Gate the entire
  UI on `bridgeStatus === 'connected'` when not on localhost; never expose a
  serverless endpoint that accepts a GitHub token.

### 6. Repo ↔ checkout ↔ target URL wiring

Extend the existing `portRoots: Record<targetUrl, absPath>` in
`claudeSlice.ts:90,110-119` (already the real source of truth, persisted to
`localStorage['dev-editor:claude:port-roots']`) with a parallel
`repoBindings: Record<targetUrl, {owner, repo, branch, localPath}>`.

Repo metadata in `localStorage` is fine; **the token is not** and stays in
`~/.paint/credentials.json`. If no local clone exists, offer to clone into a
user-chosen directory, reusing `lib/folderPicker.ts`.

### 7. UI

- **Setup** extends `ConnectModal.tsx`, which is already multi-step (URL/port →
  optional project folder with Browse → confirm → scan). Add: Connect GitHub →
  pick repo → **create or select branch** → confirm. Reuse the existing
  two-phase `setPendingConnection`/`finalizeConnection` flow
  (`uiSlice.ts:120-140`).
- **New right-panel tab `'source'`** replacing the commented-out `'claude'`
  entry in `PanelTabs.tsx:26`. Shows: bound repo + branch, the pending edits
  with their resolved file:line, **refusals with reasons**, a **Save to branch**
  button (one commit per batch), and a **Create PR** button.
- Per-element indicator in the Design panel: mapped (file:line) vs unmapped.

### 8. Security + `CLAUDE.md` amendments

- **Bridge has no auth today** — its only gate is an origin allowlist
  (`bridge/server.ts:23-38`) admitting *any* `localhost:*` origin, with no
  token or session. Putting `git push` and a GitHub token behind that is a real
  expansion. Add a per-session bridge token before shipping this.
- The **terminal server is worse and should be fixed first**:
  `bin/terminal-server.js:102` calls `server.listen(TERMINAL_PORT)` with **no
  host argument**, binding `0.0.0.0`, with `Access-Control-Allow-Origin: *` and
  no auth on the WebSocket upgrade — an unauthenticated remote shell. Adding
  credentials to the machine while that is open is not defensible.
- `validateProjectRoot` permits any directory under `$HOME` and knows nothing
  about git; a hostile `.git/hooks` or `.git/config` (`core.fsmonitor`,
  `core.sshCommand`) is command execution. Add a git-specific check.
- Amend **Architecture rule 4** (currently "Localhost only … Proxy MUST NOT
  forward to external hosts") and the **Security** section to cover the new
  deliberate egress to github.com. Phase 1 keeps the proxy localhost-only; only
  the git/GitHub client talks outward.

---

## Phase 2 — staging / preview URLs

Separate, lands after Phase 1 is proven.

- Collapse the **four duplicate `isLocalhostUrl` copies** into the one in
  `lib/utils.ts:88-96` (which currently has **no callers** — it is dead code),
  removing `api/proxy/[[...path]]/route.ts:1454`,
  `api/sw-fetch/[[...path]]/route.ts:31-42`, `bridge/proxy-handler.ts:36-43`.
  The bridge copy must also stop *silently* falling through to a stale
  module-global `storedTargetUrl`.
- Add real **client-side** validation — `TargetSelector.tsx:32-42` and
  `ConnectModal.tsx:120-141` validate nothing today, so a bad URL fails as a
  cryptic 400 or an 8-second SW timeout.
- **SSRF guard**: an unrestricted proxy on a deployed instance is an open
  proxy. Deny private ranges, link-local, and `169.254.169.254`.
- **SW proxy becomes the only supported mode for remote** — it is the only one
  that preserves `<script>` tags; the other two strip all of them, so remote
  client-rendered sites would render blank.
- Staging builds must ship the plugin (`enableInProduction`) or **no
  deterministic editing is possible there** — see the honest-limits note below.
- `normalizeTargetUrl` (`lib/utils.ts:102-108`) returns `parsed.origin` and
  **discards the path**, which breaks any site served under a subpath.

---

## Verification

The repo has **zero tests** and no test script in `package.json` — CI runs only
Biome and a build. Determinism is this feature's entire selling point, so it
cannot ship untested. Minimum:

1. **Unit tests for `tailwindRewriter`** (pure, no I/O) — add `bun test` and a
   `test` script. Table-driven: property × value × existing-class-list ×
   breakpoint → expected class edit **or expected refusal**. The refusal cases
   matter as much as the successes.
2. **Unit tests for the token-scale reader** against both a v3 JS config and a
   v4 `@theme` CSS file.
3. **Plugin fixture test**: compile a small JSX file, assert the stamp's
   line/col match the source.
4. **End-to-end, manual for now**: fixture Next app + plugin → `paint start` →
   connect → select element → change padding → assert the file on disk changed
   to the expected class, the dev server hot-reloaded, and `git log` shows one
   commit on the selected branch.
5. **Git layer**: run against a throwaway repo in a temp dir — dirty tree,
   rejected push, invalid branch name.

---

## Honest limits

1. **Dynamic `className` will refuse often.** `clsx(...)`, `cn(...)`, template
   literals, and variable class strings are the norm in real Tailwind
   codebases, and none can be safely rewritten deterministically. Expect a
   meaningful share of edits to be un-appliable. This is the direct cost of
   removing the AI — an AI could read intent from surrounding code; a
   deterministic rewriter cannot.
2. **The Next.js + Turbopack tax is real** — a Babel plugin disables
   Turbopack in the user's own project. See §1 for the three options.
3. **Staging needs the plugin in the staging build.** A normal production
   build carries no source mapping, so on a plain deployed URL, deterministic
   editing is impossible — only a CSS-override fallback would work there.
   Phase 2 is "staging builds that opt in", not "any URL".
4. **The plugin means modifying the user's project**, which the SW proxy was
   specifically built to avoid (`CLAUDE.md`: "No script tags or project
   modifications needed"). That trade-off is inherent to the choice of
   deterministic mapping.
