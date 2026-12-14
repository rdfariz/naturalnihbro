# naturalnihbro

**Make Indonesian text read like a person wrote it.**

naturalnihbro is an agent skill for writing, editing, and reviewing text in bahasa Indonesia. It follows the standard spelling and grammar rules (KBBI, EYD V), matches the register to where the text will appear, strips the patterns that give away machine-written prose, and keeps the author's own voice.

It uses the open [Agent Skills](https://agentskills.io) format (`SKILL.md`). It is not tied to Claude: the same folder works in any AI agent that loads skills or follows instructions from a file, including Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, and OpenCode.

Version **1.0.0** (December 14, 2026). The skill's rules are written in Indonesian, since that is the language it edits.

## What it does

naturalnihbro combines two Indonesian writing skills that cover different halves of the job:

- **[bahasa-skills](https://github.com/alvinindra/bahasa-skills)** handles *writing*. It provides anti AI-slop rules, standard word forms, EYD V spelling, five formality registers, and category rules for marketing, websites and UX copy, SEO, and academic writing.
- **[humanizer-indonesia](https://github.com/adhiprib/humanizer-indonesia)** handles *rewriting*. It provides an 8-step workflow for text that sounds stiff, translated, or model-generated, with a catalog of Indonesian AI tells, calque checks, author voice presets, and an audit procedure for text already edited by Gemini or ChatGPT.

A router file ([SKILL.md](SKILL.md)) sits on top. It picks a workflow from the request, maps registers between the two sources, and settles the eight places where their rules disagree.

## Four workflows

| Workflow | Use it when | What you get back |
|---|---|---|
| **A. Write** | You need new text: a caption, article, email, landing page, abstract | The finished text, plus any assumptions |
| **B. Check** | You want spelling, standard words, and slop phrases flagged, or a light edit | A findings report, sentence by sentence |
| **C. Humanize** | Existing text reads stiff, machine-made, or translated from English | Revised draft, audit findings, word-choice decisions, before/after metrics, items for you to confirm |
| **D. Audit** | Another model already edited the text and you want to know what it broke | Old vs new comparison, then questions on the decisions that are yours to make |

The category comes from where the text will be published, not from its topic. An article about a product is still an SEO article, and a caption about a research result is still a caption.

## Installation

### Option 1: skills CLI (any supported agent)

The [`skills` CLI](https://github.com/vercel-labs/skills) detects the agents on your machine and installs into the right folder:

```bash
npx skills add rdfariz/naturalnihbro
```

When it lists the skills it found, pick **naturalnihbro** only. The other entries are the sub-skills inside `skills/`, and the router already loads them.

### Option 2: clone into your agent's skills folder

Clone the whole repository so the folder is named `naturalnihbro`:

```bash
git clone https://github.com/rdfariz/naturalnihbro <skills-folder>/naturalnihbro
```

Common skills folders (user-level, so the skill works in every project):

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` or `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| Cursor | `~/.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

For a single project, use the same folder name inside the project instead (for example `.claude/skills/` or `.agents/skills/`). Folder names change between agent releases, so check your agent's documentation if the skill does not show up. Restart the agent or open a new session after installing.

On Windows, replace `~` with `$env:USERPROFILE` in PowerShell, for example:

```powershell
git clone https://github.com/rdfariz/naturalnihbro "$env:USERPROFILE\.claude\skills\naturalnihbro"
```

### Option 3: agents without skills support

Clone the repository anywhere and add one line to your agent's instruction file (`AGENTS.md`, `GEMINI.md`, `.cursorrules`, a system prompt, and so on):

```
For any task that writes, edits, or reviews Indonesian text, read and follow <path>/naturalnihbro/SKILL.md.
```

This repository also ships an [AGENTS.md](AGENTS.md) with that instruction, so agents that read `AGENTS.md` pick it up when the repo sits in their workspace.

### Claude.ai and other chat apps

Zip the `naturalnihbro` folder (with the folder itself at the root of the archive) and upload it in the Skills section of the app's settings. For chat apps without skill uploads, such as the ChatGPT or Gemini web apps, humanizer-indonesia ships a [portable version](https://github.com/adhiprib/humanizer-indonesia/tree/main/portable) you can paste as custom instructions.

## Usage

The skill activates on its own whenever the task involves Indonesian text. You can also call it by name. In agents without slash commands, just write "naturalnihbro" in the request.

```
/naturalnihbro tulis caption IG untuk kopi susu gula aren, persona teman, 3 varian
/naturalnihbro cek draf-email.md ragam konsultatif
/naturalnihbro humanize abstrak.docx akademik
/naturalnihbro audit bab3-gemini.md, versi lamanya bab3.md
```

The original `/humanizer-id` trigger still works.

## Checker scripts

Both scripts need Python 3 and nothing else. They only read the file you pass in: no network access, and no files are written. Agents that cannot run shell commands skip them and scan by hand instead.

```bash
python skills/bahasa-inti/scripts/periksa.py --ragam konsultatif draft.md
```

`periksa.py` flags non-standard spellings, slop phrases, dashes used as style punctuation, *di-*/*di* errors, title capitalization, and SEO title length (`--seo`). Registers: `beku`, `resmi`, `konsultatif`, `santai`, `akrab`.

```bash
python skills/humanizer-indonesia/scripts/metrik.py draft.md --preset semiformal
```

`metrik.py` measures sentence rhythm, nominalization, connectors, filler-word density, three-item lists, and pre-emptive denials ("ini bukan berarti..."). Presets: `akademik`, `ajar`, `semiformal`. Its thresholds were calibrated on one author's corpus (the humanizer-indonesia author), so read the numbers as direction, not a verdict.

A clean result from both scripts does not mean the text is good. Calques and sentences that could fit any topic only show up when someone reads the text.

## Use your own voice

Humanizing works best when the agent has samples of your writing:

1. Attach two or three pieces you wrote and ask for edits in that style.
2. Or build a permanent preset: copy `skills/humanizer-indonesia/references/voice-template-id.md` to `voice-<yourname>-id.md` and fill it in from your own writing. The skill uses any `voice-*.md` preset other than the original author's.

Without samples, the skill uses a neutral voice for the register and says that no voice calibration was done.

## Limits

- Humanized output is a **draft for you to edit**, not finished text. The measurements recorded in humanizer-indonesia show that the author's own hand edits move the result more than any automated pass.
- This is not a tool for beating GPTZero, Turnitin, or other AI detectors. If your school, journal, or employer requires you to disclose AI use, disclose it.
- English text, patents, contracts, regulations, direct quotes, and validated research instruments are not rewritten.
- Numbers, citations, and claims are never changed silently. Anything doubtful goes on the list of items for you to confirm.

## Repository layout

```
naturalnihbro/
├── SKILL.md                     router: workflow choice and conflict rules
├── AGENTS.md                    pointer for agents that read AGENTS.md
├── README.md
├── LICENSE
├── lisensi/                     original MIT licenses of both source projects
└── skills/
    ├── bahasa-inti/             core rules, EYD V, standard words, periksa.py
    ├── bahasa-marketing/        captions, ads, promo email, social media
    ├── bahasa-website/          landing pages, microcopy, UX writing
    ├── bahasa-seo/              SEO articles, keywords, titles and meta
    ├── bahasa-peneliti/         theses, journals, abstracts, citations
    └── humanizer-indonesia/     8-step humanizing workflow, AI-tell catalog, voice presets, metrik.py
```

## Credits and references

naturalnihbro is built on two open-source projects. Everything under `skills/` is copied from them without changes, and credit for those rules, catalogs, and scripts belongs to their authors.

| Project | Author | Version used | License |
|---|---|---|---|
| [alvinindra/bahasa-skills](https://github.com/alvinindra/bahasa-skills) | Alvin Indra | 1.4.1, commit `3db6504` (Nov 22, 2026) | MIT |
| [adhiprib/humanizer-indonesia](https://github.com/adhiprib/humanizer-indonesia) | Pribadi Mumpuni Adhi | 1.7.2, commit `05231b5` (Nov 18, 2026) | MIT |

From **bahasa-skills**: all five skills (bahasa-inti, bahasa-marketing, bahasa-website, bahasa-seo, bahasa-peneliti) and `periksa.py`. The research behind it, sample outputs, and its sources (Ivan Lanin's register framework, the *excess vocabulary* study, the Antislop framework, and others) are in the `sumber/` and `penelitian/` folders of the original repo.

From **humanizer-indonesia**: its `SKILL.md`, the `id-ai-tells.md` catalog, the `voice-prib-id.md` voice preset and its template, and `metrik.py`. The detector measurement history and the portable version for ChatGPT and Gemini are in the original repo.

Added by naturalnihbro: the router `SKILL.md` (workflow selection, register mapping, eight rulings on conflicting rules, script usage), `AGENTS.md`, and this README.

If you find this useful, star both source repositories.

## License

MIT, see [LICENSE](LICENSE). The original licenses of both source projects are kept in [lisensi/LICENSE-bahasa-skills](lisensi/LICENSE-bahasa-skills) and [lisensi/LICENSE-humanizer-indonesia](lisensi/LICENSE-humanizer-indonesia).
