# Editing this site

Plain HTML, CSS and JavaScript. No framework, no build step — `vercel.json`
sets `buildCommand: ""`, so Vercel serves `public/` exactly as it finds it.
Edit a file, push, and the change is live in about twenty seconds.

---

## The short version

Three ways to make a change, easiest first.

**1 · In the browser.** Open the file on
[github.com/Orsolya489/orsolyagorcz](https://github.com/Orsolya489/orsolyagorcz),
click the pencil, type, commit. No laptop setup. Fine for changing words.

**2 · Locally.** Edit in any editor, then:

```bash
node server.js
```

Open `http://localhost:4321`. The server mimics Vercel, including clean URLs,
so `/case-study-04-signal` serves `case-study-04-signal.html` the same way the
real site does. Ctrl-C stops it.

**3 · Ship it.**

```bash
git add -A && git commit -m "what changed" && git push
```

Pushing `main` deploys. There is no staging step and no undo button, so the
local preview is worth the twenty seconds it costs.

---

## Where things live

Everything served to the public is in `public/`. Everything else in the repo is
working material.

| File | What it is |
|---|---|
| `index.html` | Home: hero, work cards, about, contact |
| `case-study-01-tribe.html` | Tribe |
| `case-study-02-mindure.html` | Mindure |
| `case-study-04-signal.html` | Signal |
| `orsolya-gorcz-cv-2026.html` | CV — `noindex` |
| `system.html` | Design system reference — `noindex` |
| `case-study-tribe.html` | Older Tribe draft — `noindex`, unlinked |

The home page links to three case studies: Tribe, Mindure, Signal. Everything
marked `noindex` is reachable by URL but kept out of search results by
`vercel.json`.

Images, video and the Signal prototype live in folders beside the pages —
`public/signal/`, `public/tribe/`, and so on.

---

## The shared files

These five are loaded by more than one page. **A change here changes every page
that loads it.** That is the whole point of them, and also the main way to break
something without noticing.

| File | Loaded by | Owns |
|---|---|---|
| `site-ui.css` | every page + `system.html` | Shared tokens, interaction states, buttons, chips, tables, figure frames |
| `site-motion.css` | home + 3 case studies | The motion system |
| `site-motion.js` | home + 3 case studies | Motion behaviour and the reduced-motion choice |
| `site-mobile.css` | home + 3 case studies | The phone layer |
| `site-mobile.js` | home + 3 case studies | Phone-only behaviour |
| `site-header.css` | 3 case studies only | The case-study header |
| `site-consent.js` | every page | Analytics consent |

The CV and the old Tribe draft load none of them — they are self-contained, so
a shared-file change will not reach them.

### Tokens

Colours, type and spacing are CSS custom properties, not literal values.
`site-ui.css` defines the shared set; each page also has its own `:root` block
for tokens only that page uses. Change the token, not the rule that uses it —
that is how the pages stay consistent with each other.

---

## Things that break other pages

**Deleting CSS.** This has bitten before: a stray `}` left behind after removing
a rule from `site-ui.css` swallowed the type tokens and the live site lost its
typography. After any deletion in a shared file, check the braces balance and
load every page, not just the one you were working on.

```bash
node -e "const s=require('fs').readFileSync('public/site-ui.css','utf8');console.log('{',(s.match(/{/g)||[]).length,'}',(s.match(/}/g)||[]).length)"
```

The two numbers must match.

**Renaming a page.** URLs are in `vercel.json` as redirects, and old links exist
in the wild. If a page is renamed, add a redirect from the old path rather than
letting it 404.

**Duplicate `id` attributes.** The case-study pages bind JavaScript by `id`. Two
elements with the same one and the script silently drives the wrong element.

**Scratch files.** Anything named `public/_*.html` or `public/_*.js` is
gitignored and never deploys. Useful for trying something against the real
server without risking a push.

---

## Not in git

`source/` is gitignored. It holds the twenty working documents behind the Signal
case study — methods, maths, the prompt corpus, the risk register, the grounding
notes. **This GitHub repo is public**, so anything committed there becomes
world-readable. That folder stays local until publishing it is a decision rather
than an accident.

It also means `source/` is not backed up by pushing. If the laptop goes, so does
it.

---

## If something goes wrong

Nothing is lost. Every deploy is a commit.

```bash
git log --oneline -10          # find the last good one
git revert <hash>              # undo it as a new commit
git push                       # redeploy
```

`git revert` is safer than `git reset` here, because it undoes the change
without rewriting history that is already pushed.
