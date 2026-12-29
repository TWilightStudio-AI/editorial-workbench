English | [繁體中文](README.zh-TW.md)

# editorial-workbench

## Why & Highlights ／ 推廣重點

> **An editorial desk where approval means something: change the text and it expires.**<br>
> **核准才算數的編輯台：稿子一改，核准就失效。**

Writing tools help you draft, then lose track of which version was approved against which sources.<br>
寫作工具幫你起稿，卻記不住核准的是哪一版、依據哪些來源。

- **Immutable versions with diff and restore**<br>版本不可改寫，可比對可還原
- **Rule-based review and source adjudication**<br>規則審稿與來源裁定
- **Video plan draft only after human approval**<br>人工核准後才產影片企劃草稿
- **Local by default (UI and rules in Traditional Chinese)**<br>預設只在本機（介面與規則為繁中）

## Quickstart

```powershell
git clone https://github.com/TWilightStudio-AI/editorial-workbench.git
cd editorial-workbench
pip install -r requirements.txt
mkdir library
Set-Content library\INDEX.yaml 'active_assets: {}'
$env:WORKBENCH_LIBRARY_ROOT = "$PWD\library"
.\start.ps1
```

Then open `http://127.0.0.1:8765`. The interface and review rules are Traditional Chinese.

---

## Full documentation

A local, document-centred editorial workbench. Upload or paste a manuscript, run a rule-based review over it, keep every save as an immutable version, gate approval on a human, and derive a structured video plan from an approved piece.

## What it does / why

Editorial work has a shape: draft, review, revise, approve, and only then commission anything downstream. Tools usually implement the drafting and lose the rest — no version that survives, no record of who approved what against which text, nothing stopping a downstream task from being created against a draft that has since changed.

This keeps that chain intact, and it runs entirely on your own machine.

- **Two front doors.** A newsroom review flow, and a writing assistant. The card machinery behind both stays internal.
- **Immutable versions.** Every valid save creates a new version; the original hash is never rewritten. Restoring an old version creates a *new* version rather than deleting history. Any two versions can be diffed.
- **Rule-based review.** A local pass over high-risk stock phrases, repeated punctuation, formatting and over-long paragraphs. Results are stored with the cards, templates, personas and input hash used for that run.
- **Source-claim adjudication.** Claims extracted from attachment filenames, in-text URLs and byline lines are marked confirmed, doubtful, or a gap. A piece with no sources cannot unlock the flow with invented claims.
- **An approval that expires.** Human approval binds to the current revision, the current review record and a full snapshot of the source adjudication. Change any of them and the approval invalidates itself automatically.
- **A video plan, only after approval.** 30/60/90-second and long-form skeletons, interview and camera tasks, risk gaps and next steps. It is always labelled a draft and never dispatches work.
- **Stale-tab safety.** Every write compares against the version the front end was showing. An old tab gets a 409 rather than overwriting newer work.

## Requirements

- Python 3.10 or newer.
- `PyYAML` — `pip install -r requirements.txt`. That is the only dependency.
- **Optional, for the writer engine:** a `codex` CLI on `PATH`, signed in. `data/engine.json` defines the command; it runs read-only sandboxed with user config ignored. Without it the writer engine is unavailable and the rest of the application still works.
- **Optional, for the media pipeline:** `ffmpeg` and `ffprobe`, plus a local faster-whisper model snapshot. `FFMPEG_DIR` points at the binaries if they are not on `PATH`; `data/media_config.json` sets the model, device and language.

## Install and run

```powershell
git clone https://github.com/TWilightStudio-AI/editorial-workbench.git
cd editorial-workbench
pip install -r requirements.txt
.\start.ps1
```

Or directly:

```
python app.py --host 127.0.0.1 --port 8765
```

Then open `http://127.0.0.1:8765`. The SQLite database is created under `data/` on first run.

### External corpora

Two optional read-only sources are configured by environment variable, and the application never modifies either:

| Variable | What it points at |
| --- | --- |
| `WORKBENCH_LIBRARY_ROOT` | A card library directory containing an `INDEX.yaml` |
| `WORKBENCH_NEWS_CORPUS_ROOT` | A news-analysis corpus directory |

**No card library is included, and the server needs one to start.** Point `--library-root` (or `WORKBENCH_LIBRARY_ROOT`) at a directory with an `INDEX.yaml`; a file containing just `active_assets: {}` starts with an empty library. `src/catalog.py` treats `INDEX.yaml` as the single source of truth for cards, templates and persona cards.

## Security boundaries — read before exposing this

- **Binds `127.0.0.1` only by default.** Binding anywhere else requires setting `allow_external: true` *and* a password in `data/access.json`; without both, startup fails rather than opening quietly.
- **There is no HTTPS.** Exposed, everything is plaintext HTTP — the password and every manuscript can be read or altered by anyone on the path. Suitable for a LAN or a trusted overlay network. **Never port-forward this to the internet.**
- **One shared password.** No accounts, no MFA, no audit trail. Sessions live in memory and are lost on restart. Once past the login, a user has everything: editing, approval, and creating video-plan drafts.
- **`data/access.json` is gitignored, and must stay that way.** It holds a plaintext shared password. The `.gitignore` here excludes everything under `data/` except the three shipped configuration files.
- The server does reject non-local `Host` headers, cross-site writes and non-JSON writes. That is hardening, not safety.

## Data

`data/` is gitignored except for three configuration files that ship with the application: `engine.json` (the writer engine command), `media_config.json` (whisper model and upload limit) and `writer_cards.json` (three writer presets). Everything else there — `studio.db`, uploaded media, `access.json`, temporary files — is yours and stays local.

## Tests

```
python -m pytest
```

85 pass, 2 skip. They cover the card adapter, manuscript immutability, review rules, the media server, the stale-revision contracts and the approval-invalidation logic.

## Limitations

- **Only the local rules engine is wired in by default.** Semantic review — source questioning, readability, interest, depth — is marked as awaiting a model, and the interface says so rather than pretending an AI editor approved something.
- **The video plan is a traceable skeleton**, permanently labelled a draft, and never dispatches work.
- **A human can finalise a piece before semantic review exists.** The interface and the risk list make that visible; nothing lets it be passed off as having been reviewed.
- **The interface and review rules are Traditional Chinese.** The rule-based review is written for Chinese prose.
- **The card and template features need an external library** that is not shipped, as above.
- **`data/engine.json` invokes the `codex` CLI by name.** That is a real runtime dependency, not a label.

## License

MIT. See [LICENSE](LICENSE).

A Traditional Chinese version of this document is in [README.zh-TW.md](README.zh-TW.md).
