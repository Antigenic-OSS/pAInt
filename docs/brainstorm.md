# pAInt — Brainstorm

Working space for ideas that are not yet committed. Nothing here is a promise.

**How this doc fits the workflow**

```
docs/brainstorm.md   →   specs/<nnn>-<slug>/   →   plans/<slug>.md   →   implementation
   (why / maybe)          (what, agreed)          (which files)         (code)
```

An idea graduates out of this doc the moment someone is willing to write the
spec. Ideas that get rejected move to [Parking Lot](#parking-lot) with the
reason, so we stop re-litigating them.

Edit freely — add ideas under the theme they belong to, keep the shape
(`What / Why / Effort / Open questions`) so entries stay comparable.

---

## Where we are today (v0.3.4)

Shipped surface, from the code rather than the roadmap:

| Area | State |
|---|---|
| Connection | SW proxy (default), Next.js reverse proxy, bridge server for Vercel deploys |
| Inspection | Hover/click select, DOM tree, `src/inspector/` injected via proxy |
| Left panel | Layers, Pages, Components, Add Element, Terminal (xterm + node-pty) |
| Right panel | Design, Variables, Changes, Claude, Console |
| Style editing | Text, background/gradient, border, shadow/blur, layout, size, position, appearance, SVG, raw properties |
| Roundtrip | Changelog export → paste into Claude Code; Claude CLI analyze/apply routes |
| Distribution | `@antigenic-oss/paint` global CLI, `paint start` |

Specs delivered: `001` visual editor → `008` SW proxy. Plans in `plans/` that
have **not** landed yet: `image-replacement-tab`, `auto-background-ai-scan`,
`stream-claude-to-terminal`, `component-path-file-scan`.

## Known gaps (evidence, not opinion)

1. **No automated tests anywhere.** No `*.test.*` / `*.spec.*` in the repo, no
   test script in `package.json`. CI runs Biome and a build. The proxy +
   inspector + postMessage contract is exactly the kind of thing that breaks
   silently, and it is the part with the most historical bug reports (see
   "Infinite Iframe Reload" in `CLAUDE.md`).
2. **Edits are inline styles with `!important`.** Faithful as a preview,
   lossy as a source of truth — the changelog carries the intent, but nothing
   validates that what Claude writes back reproduces what the user saw.
3. **One element, one breakpoint, one state.** No multi-select, no
   `:hover`/`:focus`/`:active` editing, no per-breakpoint change records.
4. **Three connection modes** (SW proxy, Next.js proxy, bridge) with
   overlapping responsibilities and no compatibility matrix telling a user
   which one their framework needs.

---

## Idea backlog

### Theme 1 — Connection & compatibility

**1.1 Framework compatibility matrix + connection self-test**
*What:* A `/docs` table of frameworks × connection modes, backed by a
"Test connection" button that reports what actually worked (SW registered?
inspector injected? CSS reachable? scripts stripped?).
*Why:* Today a failed connect is indistinguishable from an unsupported
framework. This is the #1 first-run cliff.
*Effort:* M. *Open:* do we need real fixtures per framework, or is a
runtime probe enough?

**1.2 Collapse to one connection mode**
*What:* Make the SW proxy the only path; keep the bridge purely as a
privileged-operations channel (fs scan, Claude CLI), not a second proxy.
*Why:* `src/app/api/proxy/`, `src/proxy.ts`, and `src/bridge/proxy-handler.ts`
solve the same problem three times.
*Effort:* L. *Open:* what breaks for non-SW contexts (HTTP on a non-localhost
host, older browsers)?

**1.3 HTTPS and non-localhost dev targets**
*What:* Support `https://localhost:*` and `*.localhost` / `127.0.0.1` aliases
cleanly, including self-signed certs.
*Why:* Plenty of dev setups (Vite `--https`, Rails, custom hostnames) are
locked out by the current validation.
*Effort:* M. *Open:* does this weaken the localhost-only security rule? Needs
an explicit allowlist, not a relaxed regex.

### Theme 2 — Editing depth

**2.1 Pseudo-state editing (`:hover`, `:focus`, `:active`, `:disabled`)**
*What:* A state toggle in the Design panel header; edits recorded against the
state, not just the base rule.
*Why:* Hover styles are among the most-tweaked properties in real design work
and are currently unreachable.
*Effort:* L — needs a real stylesheet rule injected into the iframe rather
than inline styles, plus changelog format changes. *Open:* does the changelog
format stay backward compatible, or do we version it?

**2.2 Images panel** (plan already written: `plans/image-replacement-tab.md`)
*What:* Browse `public/` assets, click to swap an `<img src>`.
*Why:* Plan is done and scoped; it's the cheapest visible win in the backlog.
*Effort:* S–M.

**2.3 Multi-select + copy/paste styles**
*What:* Shift-click in the Layers tree or preview to select several elements;
apply one edit to all. Copy the computed style set from one element to another.
*Why:* Editing six cards one at a time is where the tool feels slowest.
*Effort:* M. *Open:* how does a multi-element change serialize into the
changelog — one entry per element, or a grouped entry with a shared selector?

**2.4 Transition & animation editor**
*What:* Visual editing of `transition-*`, plus a keyframe timeline for simple
animations.
*Why:* Motion is the most common "I'll just do it in code" escape hatch.
*Effort:* L. *Open:* is this in scope for a *style* editor, or a separate tool?

### Theme 3 — Source-of-truth roundtrip

**3.1 Tailwind-class output instead of raw CSS**
*What:* Use `tailwindClassParser` + the detected Tailwind config to express a
change as a class swap (`p-4` → `p-6`) when an exact token exists, and fall
back to raw CSS when it doesn't.
*Why:* Claude currently has to reverse-engineer the intent; a class swap is an
unambiguous edit, which cuts both token use and apply errors.
*Effort:* M–L. *Open:* what do we do with arbitrary values — emit `p-[26px]`
or refuse and keep raw CSS?

**3.2 Verify-after-apply**
*What:* After Claude writes to source, reload the target and diff the computed
styles against what the user approved. Report drift.
*Why:* Today "applied" means "the CLI exited 0", not "the page looks right".
*Effort:* M. *Open:* how much drift is acceptable before we call it a failure?

**3.3 Component-level edits**
*What:* When `componentMatcher` maps an element to a React component, offer to
apply the change to the component definition (all instances) rather than the
one node.
*Why:* Most real edits are component edits made on an arbitrary instance.
*Effort:* L. *Open:* needs a clear UI distinction, or users will change 40
cards thinking they changed one.

### Theme 4 — Claude integration

**4.1 Stream Claude output into the embedded terminal**
(plan exists: `plans/stream-claude-to-terminal.md`)
*Why:* The apply step is currently a progress bar over an opaque process.
*Effort:* M.

**4.2 Changelog → branch + PR**
*What:* One action: apply the changelog on a new branch, commit with a
generated message, open a PR.
*Why:* Closes the loop for teams that review visual changes like any other
diff.
*Effort:* M. *Open:* this puts git credentials in scope — likely bridge-only,
never in the deployed web build.

**4.3 Undo an applied change set**
*What:* Keep the pre-apply file contents; offer a one-click revert.
*Why:* The single biggest reason to distrust the Apply button.
*Effort:* S–M (we already parse diffs in `diffParser`).

### Theme 5 — Design system awareness

**5.1 Breakpoints from the project's Tailwind config**
*What:* Replace hardcoded Mobile/Tablet/Desktop with the target's real
breakpoints; record changes per breakpoint.
*Why:* Editing at 375px and emitting an unscoped rule is a correctness bug,
not a limitation.
*Effort:* M. *Open:* changelog format change again — pairs with 2.1.

**5.2 Token drift warnings**
*What:* When an edit sets a value close to but not equal to an existing CSS
variable or Tailwind token, suggest the token.
*Why:* Keeps a visual editor from quietly eroding the design system.
*Effort:* S–M on top of `cssVariableUtils`.

**5.3 Contrast / a11y checks on edited elements**
*What:* Inline WCAG contrast ratio on any color edit; flag failures.
*Effort:* S.

### Theme 6 — Quality & infrastructure

**6.1 Playwright smoke test for the proxy + inspector loop** — *highest
confidence-per-hour item in this doc.*
*What:* Boot a fixture app, connect through the SW proxy, assert:
inspector ready, element selectable, style edit applied, no reload loop.
*Why:* Every severe bug this project has had lives on that path, and nothing
guards it. Chromium and Playwright are already available in CI-like envs.
*Effort:* M.

**6.2 Unit tests for the parsers**
*What:* `gradientParser`, `shadowParser`, `tailwindClassParser`,
`diffParser`, `cssVariableUtils` — pure functions, trivially testable.
*Effort:* S. Best first PR for a new contributor.

**6.3 Typed postMessage contract**
*What:* Single source of truth for message types shared by editor and
inspector, with a runtime check at the boundary.
*Why:* The editor/inspector split is a distributed system with no schema.
*Effort:* S–M.

### Theme 7 — Distribution & DX

**7.1 `paint.config.json`** — per-project target port, project root, ignored
selectors, so a repo can check in its pAInt setup. *Effort:* S.

**7.2 `paint doctor`** — one command that reports Node/Bun version, port
conflicts, Claude CLI presence, SW support. *Effort:* S.

**7.3 VS Code / editor embedding** — run the editor in a webview panel next to
the code. *Effort:* L. *Open:* does this compete with the terminal panel we
already ship?

---

## If we only pick three

1. **6.1 Playwright smoke test** — the rest of this list is riskier to build
   without it. Buys back every future refactor.
2. **2.2 Images panel** — plan is already written; ships visible value fast.
3. **3.1 Tailwind-class output** — the strategic one. It changes pAInt from
   "describes what you did" to "says what to write", which is the actual
   pitch of the tool.

Honorable mention: **4.3 undo-applied-changes** is small and removes the main
reason people hesitate to click Apply.

## Parking lot

Ideas considered and set aside — reopen only with new information.

- **Light theme / theme toggle** — architecture rule #1 in `CLAUDE.md`.
- **Editing non-localhost sites** — security rule #4. The proxy must never
  forward to external hosts.
- **Re-enabling target-page `<script>` tags** — root cause of the infinite
  reload loop. Revisit only with a mechanism that survives client-side routers
  rewriting `window.location`.
- **A drag-and-drop page builder** — pAInt edits existing projects; becoming a
  builder puts it against GrapesJS/Webstudio/Puck (see
  `docs/visual-editor-extensions.md`) with none of their traction.

## Open questions for the team

1. Is the changelog format versioned? Themes 2 and 5 both need to extend it,
   and doing that twice incompatibly will hurt.
2. Who is the primary user — a developer editing their own app, or a designer
   handed a repo? Several items above (3.3, 4.2, 7.3) resolve differently
   depending on the answer.
3. Is the bridge server a long-term component or a Vercel-deployment
   stopgap? 1.2 depends on the answer.
