# jona.no

A personal site styled as a Windows 95 desktop — draggable windows, a Start menu, a
taskbar, and a handful of "apps" (Internet Explorer 3 showing my home page, which is what opens at
`/`; Word 97 showing my CV; Notepad, WordPad, My Computer, Recycle Bin, Personal), a Documents
folder of markdown write-ups, a Domains folder of shortcuts to every domain I own, plus standalone
web apps (e.g. the Floor Planner) embedded in their own windows.

Live at **[jona.no](https://jona.no)** (the older `jonas-jensen.com` redirects there — see
[Domains](#domains)).

Built with **React 19**, managed end-to-end by **[Vite+](https://viteplus.dev/)** (the `vp`
CLI — Vite/Rolldown build, Oxlint, Oxfmt, Vitest). The Windows 95 UI is **our own component
library** (`src/win95/`) — no third-party UI dependency.

## The `src/win95/` component library

The chrome is built from scratch on a single foundation sheet, `src/win95/theme.css`, whose
every value is taken from a Microsoft primary source rather than reverse-engineered by eye:

- **Palette** — the "Windows Standard" scheme, i.e. the GDI `GetSysColor()` defaults
  (`COLOR_3DFACE` `#c0c0c0`, `COLOR_ACTIVECAPTION` the solid navy `#000080`, `COLOR_3DDKSHADOW`
  true black `#000000`, and so on).
- **Metrics** — the `GetSystemMetrics()` defaults at 96 DPI (2px 3D edge, 18px caption, 16px
  scrollbar, 8pt/11px MS Sans Serif).
- **Bevels** — the `DrawEdge()` algorithm, decoded from ReactOS's faithful user32
  reimplementation into reusable `box-shadow` recipes (`--w95-bevel-raised` / `-raised-soft`
  / `-sunken` / `-pressed`). Every raised/sunken surface in the UI is one of these tokens.

Components built on top: `Window` (drag, focus/z-order, minimize, menu slot), `MenuBar`,
`Button`, `TextArea`, `StatusBar`, `TaskBar`, `StartMenu`, `DesktopIcon`, `Clock`. Icons are
the authentic Win95 icon files in `public/img/`; the pixel font is served as a ~12 KB WOFF2
from `public/fonts/`.

The app layer is thin: `Desktop` owns window state (open set, z-order, focus, minimize) and
composes the shell; each "app" renders its body inside an `AppWindow` wrapper that pairs the
registry metadata with the live window controls.

## Embedded apps

Some "apps" on the desktop are **separate, self-contained web apps** — their own repo,
toolchain, dependencies and styles — hosted inside a Win95 window via an `<iframe>` rather
than written against `src/win95/`. The first is the **Floor Planner** (a React + Tailwind
laminate floor-layout planner, at
[`j0nas/floor-boards-planner`](https://github.com/j0nas/floor-boards-planner)). Embedding
keeps the desktop shell free of each app's dependencies and gives every app full style/JS
isolation; the Win95 chrome just supplies the window frame.

Each embedded app **is the source of truth and deploys itself** (the Floor Planner builds to
GitHub Pages on every push). The desktop embeds its _live_ deploy rather than a vendored copy,
so updating an app is just pushing that app's repo — nothing here changes.

How it fits together:

- **`worker/apps.ts`** lists each app's live deploy; the Worker serves it at `/apps/<id>/*`,
  which keeps it **same-origin** — so the `<iframe>` and the shareable `/apps/<id>/` link need
  no CORS or framing exceptions. `vite.config.ts` proxies the same list for `vp dev` /
  `vp preview`.
- **`src/apps/registry.tsx`** — an app with an `embed` path is rendered generically by
  **`src/apps/embedded/EmbeddedApp.tsx`** and is automatically given a desktop icon and a
  Start › Programs entry. No per-app component or `Desktop` wiring is needed.

### Adding an embedded app

1. In the app's own repo, set a **relative base** (`base: "./"`) so its bundle works under a
   subpath, and give it a deploy that publishes on push (e.g. a GitHub Pages workflow). Note
   its deploy URL.
2. Add it to **`worker/apps.ts`**: `"<id>": { deploy: "<app deploy URL>" }` (production and
   dev/preview both read it).
3. Drop a **`public/img/apps/<id>.svg`** icon (an SVG scales to both the 32px desktop icon
   and 16px title-bar/taskbar icon).
4. Add a registry entry to **`src/apps/registry.tsx`** with `title`, `defaultSize`, the icon
   at both `icon`/`iconSmall`, and `embed: "/apps/<id>/"`.
5. `vp check && vp build`, then commit.

## Documents

Longer-form text lives as markdown in `content/docs/` and is shown in a read-only WordPad
window, listed in the desktop's **Documents** folder and under Start › Documents. Adding one is
adding a file: the first `# ` heading is its title, the file name its slug, and it becomes
shareable at `/docs/<slug>` (e.g. [`/docs/mtg-proxying`](https://jona.no/docs/mtg-proxying)).
The markdown is compiled at build time with `marked`, so the site stays a static SPA.

## The CV

The CV at [`/cv`](https://jona.no/cv) is `content/cv/resume.en.json` (JSON Resume), and in Norwegian
at [`/cv/no`](https://jona.no/cv/no) `content/cv/resume.no.json`, rendered at build time in a Word 97
window on A4 sheets (`src/apps/word/`), with the employers' logos from `public/img/cv/logos/`. File › Print, the toolbar's Print button
and Ctrl+P print just those sheets, so saving a PDF is the way to get a copy of it.

## Private pages

Some pages are for a few people only, and this repo is public, so their content never comes
here. A private page is a folder of static files in the `jona-private` R2 bucket under
`<slug>/`, served at `/<slug>/` by the Worker (`worker/private.ts`) to whoever has its
password. The password is a Worker secret; the correct one sets a year-long cookie scoped to
the page. A page without a `password` in its entry is unlisted: anyone with the address can
read it, and this public repo names the slug. Every response under `/<slug>`, the password form included, carries
`X-Robots-Tag: noindex`.

To add one: an entry in `PAGES` (`worker/private.ts`) naming its secret, the secret's name in
`secrets.required` (`wrangler.jsonc`), `pnpm exec wrangler secret put <NAME>`, and the files
uploaded with `pnpm exec wrangler r2 object put jona-private/<slug>/<path> --file <file>
--content-type <type> --remote`. Changing a page's content is only an upload; changing its
password is `secret put` again, which signs everyone out.

A page can take part in Touchup (`touchup` in its `PAGES` entry): reviewers comment on it and edit
it in place, and their edits are applied to the page for every visitor as it's served. The page's
HTML gets Touchup's script tag (`https://touchup.jona.no/t.js`, with `data-project` set to the slug),
which does nothing for anyone who isn't a reviewer, and `@touchup/edits` (`worker/touchup/`, a build
of Touchup's `packages/edits`) fetches the project's edits with the site key (the `TOUCHUP_SITE_KEY`
secret, made under Agent in Touchup) and rewrites the page's `data-edit` elements. The entry's
`renderPhoto` is the page's own markup for a photo a reviewer added. A reviewer first signs in with
the page's password, then opens their invite link once. Someone already signed in can go back to the
password form at `/<slug>/?logg-inn`.

## Sharable app links

The desktop is routed by the focused app: every app — built-in or embedded — is shareable at
`/<id>` (e.g. `/floor-planner`, `/wordpad`), which opens the desktop with that window already
open and focused; documents likewise at `/docs/<slug>`. Opening, focusing or closing a window
keeps the address bar in sync, so the URL you copy always reflects what's on screen. The whole thing is client-side
(`src/components/desktop/route.ts`) layered on the SPA fallback — an unknown path falls
through to the shell, which opens the matching app. (The bare embedded builds stay at
`/apps/<id>/` for sharing an app on its own, with no desktop chrome.)

## Develop

```sh
vp install   # install dependencies
vp dev       # start the dev server
vp check     # format, lint, and type-check
vp build     # production build → dist/
vp preview   # serve the production build
```

## Touchup

Touchup is the review layer: select some text on the CV, or tap anything, comment on it, and an
agent picks that up over MCP, fixes the source and replies on the page. Its source is a private repo
next to this one. `index.html` loads its `t.js`, about 1.5 kB that does nothing for a visitor; the
widget loads only in a browser that opened a reviewer's invite link. The project is `jona-no` on
touchup.jona.no, comments only since the CV's text comes from `content/cv/resume.*.json`, with the
origins `https://jona.no`, `http://localhost:5173` and `http://jonass-mbp:5173`. The last is for
another device on the network, and needs `vp dev --host`.

`@touchup/vite` stamps elements with where they're written, which for the CV is `Resume.tsx`. It also
tags what the résumé files hold, so an element of the CV that shows one value whole names it
(`data-touchup-field="git:content/cv/resume.en.json#/basics/summary"`), and `index.html` names the branch
and commit it was built from (`<meta name="touchup-revision">`); a note on that element says which
value it's about. For the rest, such as dates and text with a link in it, the words of a note are what
find it in the résumé file. The agent's key is in the gitignored `.env`:
`node ../touchup/packages/cli/touchup.ts` lists the open notes, and Touchup's README has the routine
and the line that adds its MCP server. The site sends no Content-Security-Policy to the desktop, so
nothing needs adding there.

## Deploy

A **Cloudflare Worker** (`worker/index.ts`, config in `wrangler.jsonc`). Cloudflare serves the
built desktop from `dist/` as static assets, unknown paths getting `index.html`; every request
meets the Worker first, which sends the other addresses to `jona.no`, serves the private pages
from R2 behind their passwords, and serves the embedded apps under `/apps/<id>/`. Every push to `main` builds and deploys it
(`.github/workflows/deploy.yml`; repository secrets `CLOUDFLARE_API_TOKEN` and
`CLOUDFLARE_ACCOUNT_ID`). By hand: `pnpm run deploy` after `pnpm exec wrangler login`.

## Domains

**`jona.no` is the canonical domain.** `www.jona.no`, `jonas-jensen.com` and
`www.jonas-jensen.com` are the Worker's too, and `301` to `jona.no` with the path and query
kept (`ALIASES` in `worker/index.ts`). Both domains are registered at Domeneshop; their
nameservers point at Cloudflare, which serves the zones. Each hostname is a **custom domain**
in `wrangler.jsonc`: Cloudflare makes its DNS record and certificate on deploy. Both zones
have **Always Use HTTPS** on, so `http://` never reaches the Worker.

**DNSSEC** stays on: Cloudflare signs `jona.no`, and the `DS` record at the registry (Norid) is
set through Domeneshop, which also picks up a change of Cloudflare's keys by itself (it reads
the zone's `CDS` records daily). Email's records (MX, SPF, DKIM, DMARC) live in the same zone.

To add a hostname: its zone on Cloudflare, a custom-domain route in `wrangler.jsonc`, and, if
it isn't canonical, an entry in `ALIASES`.

**Never change nameservers while DNSSEC is enabled.** The registry's `DS` records pin the old
signing keys, so delegating elsewhere without removing them first makes every validating
resolver return `SERVFAIL` — a hard outage, not a degraded one. Order is: records at the new
provider → remove the `DS` records → switch nameservers → verify resolution → _then_ enable
DNSSEC at the new provider and add its `DS`.
