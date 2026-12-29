# Where we are

> Rewritten entirely at the end of every session by `/close`. Don't append. Under 100 lines.

**Updated 29 December 2026**

**Current milestone: 6, ready to deploy and proved by a real installation** (`dev/PLAN.md`).
- Its first half is done: the container image, `/health` and the guide's page, released as 0.2.0.
- Its second half, a company deploying it from its own repository, is in that company's hands.

**0.3.1 is released** (2026-10-26): on PyPI and as the image `ghcr.io/alexeiveselov92/repo-reader-mcp:0.3.1`
(amd64 and arm64, manifest `sha256:56c97d192bba…`, also tagged `sha-d8f4771`), every workflow green. The published
image, run locally as a deployment runs it: `GET /mcp` with the token `405` in 1 ms, without it `401`; `POST`
`initialize` 2 ms, `read_file` 36 ms.

## Unreleased · Lower memory use on the first mirror sync

`Mirror._served_at` yields each file's object ID and path to `ensure` as it processes each tip. Repositories
with many branches used to keep a list of every file on every tip, including unchanged files and excluded paths.
The path checks and the single batch of missing objects are unchanged. Git still lists one whole tree at a time.
No configuration change is needed.

- The regression test in `tests/test_mirror.py` uses two branches with different versions of the same file.
  It failed on 0.3.1 because the second tree was listed before the first was filtered. It now checks the
  order and verifies both objects in the mirror.
- In an isolated Linux arm64 experiment, 240 synthetic tips shared the same tree with 6,000 served files.
  Python peak RSS fell from 358.4 MiB to 40.1 MiB. Both runs passed the same expected object IDs to git.
  These numbers describe the experiment only.
- The HTTP behavior from 0.3.1 stays in place. `NoStream` answers GET of `/mcp` with `405` inside
  `BearerToken`. See `tests/test_http.py` and the gateway decision in `dev/DECISIONS.md`.

## What exists

- **Thirteen read-only tools** (`src/repo_reader_mcp/tools.py`, `about` in `server.py`):
  - **finding repositories and refs:** `list_repos`, `list_refs` (with `contains`);
  - **reading files:** `read_file`, `list_files`;
  - **history:** `log`, `show_commit`, `diff`, `blame`, `search_commits`;
  - **searching code:** `search` (across repositories), `grep` (one repository, any ref);
  - **the rest:** `read_guidance`, `about`.

  Every answer names the commit, is capped and links to the host's page.
- **From a ticket to the code (0.3.0):** `search_commits` finds commits by message across repositories, each saying
  how it reached the default branch. `list_refs(contains=…)` names the branches and tags holding a commit.
- **Refs (0.3.0)** are a name or an id, followed by `~N` / `^N` steps; the rest of git's revision syntax is refused.
- **Histories that hide commits** are judged whole, in growing batches, before anything is cut; read NUL-delimited.
- **Serving:** local, mirrored and grouped repositories; stdio and Streamable HTTP (stateless, JSON answers, no
  stream); a bearer token or a gateway; `/health`; the image on GHCR (amd64, arm64, per release, never `latest`).

## How it was verified

- All 336 tests passed on macOS and Linux. Ruff lint and format checks passed. The guide built.
- The locally built linux/arm64 image passed `.github/scripts/try-image.sh`, including a real `read_file` call.
- Earlier refuting reviews and their findings are in `dev/DECISIONS.md`.

## Next step

The maintainer can release the fix by updating `version` in `pyproject.toml`, running `uv lock`, updating the
guide's image examples and the changelog, and tagging a green commit on `main` with `v<version>`. A tag publishes
both the package and the image. Installations can then pin the new image and verify a sync with an empty cache.

## Don't

- Don't write a real company, product, repository or path anywhere here: the repository is public.
- Don't add a tool without `read_only_hint=True`, `destructive_hint=False` and its entry in
  `docs/reference/tools.md`.
- Don't pass an agent's ref to git. Check it (`check_ref`), look it up (`_revision`), and pass on the commit id.
- Don't cut a history before judging what is left out of it; don't count what is left out.
- Don't parse git's output by separators a message, a name or a path can hold: use NUL.
- Don't give git a path pattern for what include / exclude decide; give it the served files by name.
- Don't match an agent's pattern again on hidden text.
- Don't let any path but exactly `/health` past the bearer token; keep `NoStream` inside it.
- Don't publish an image as `latest`.
- Don't add a protection without a test that fails when it is removed.
