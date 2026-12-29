# Decisions

What is decided and why. Newest at the bottom; grep it.

## 2026-10-24 · An open-source, universal, read-only MCP for code

**Decision** (the author). A separate open-source project under the author's own GitHub, not any
company's: an MCP server for reading code with its git history, any branch, read-only — for any MCP client
(not tied to one model vendor) and any code host. A company's use of it — which repositories, tokens,
deployment — lives in that company's own repositories as configuration; nothing of any company is written
here.

**Why.** One tool many teams can use, configured rather than rewritten; the author's earlier
company-internal platform proved the parts (mirrors, search, safe grep, secret hiding) and showed they are
general.

## 2026-10-24 · The name keeps `mcp`; the documentation and hosting follow the author's own projects

- **The name is `repo-reader-mcp`** — the author's rule: `mcp` in the name and a meaning plain at a glance (the `-kit` names of
  the author's other projects were weighed and set aside); free on PyPI.
- **Documentation and hosting** as in the author's detectkit and pipelab: `docs/` the single source of a site built
  with Astro + Starlight; the site and an instance of the server deployed by `alexeiveselov92/pipelab`
  (`dev/DESIGN.md`, "Documentation, distribution and hosting"). Internal design, plan, decisions and research moved to
  `dev/` the same day, so the site never publishes them.

## 2026-10-24 · Python, the official MCP SDK, Apache-2.0, written fresh

- **Python 3.12 with uv**, the official MCP Python SDK (2.x: `MCPServer`, the in-process `Client` for tests).
  Installed with one command (`uvx`); the same stack as its sibling, semantic-warehouse-mcp.
- **Apache-2.0**: an explicit patent grant; the license companies take in most easily.
- **Written fresh**: the earlier platform's code belongs to the company it was written for. Its lessons are
  carried as design ([DESIGN.md](DESIGN.md), "Safety"), not as code.

## 2026-10-24 · Reading: committed content only, through git itself, never a checkout

**Decision** (the author agreed). The server reads commits — never a checkout's working files — through git's own
commands from a fixed set, arguments as a list, no Python git library. A ref an agent gives is checked (no leading `-`,
no whitespace) and resolved to a commit id; only the id reaches later commands. Paths are looked up in the commit's
tree, after `--`, literally.

**Why.** Reading commits is what lets many people read different branches of one repository at the same moment (no
working folder to share), and it keeps uncommitted files (a local `.env`) out. Git's own commands are the ones that
behave on a partial mirror (milestone 2). Resolving refs first closes a real hole: a branch can be named
`--output=<file>`, and `git diff` given that name writes the file (tried 2026-10-24).

## 2026-10-24 · include / exclude follow `.gitignore`'s habits; what is outside is never told

- A pattern with no `/` matches at any depth; a pattern naming a folder takes everything in it; `**` spans folders;
  brackets are literal. Chosen so an `exclude` written the way people write `.gitignore` keeps out what they meant.
- An excluded path is refused by name ("outside what this server serves"), judged by the path alone — never by whether
  it exists or changed. A commit's or a diff's file list says how many files it doesn't show, never which.

## 2026-10-24 · Answers in plain text that names the commit; capped; a few things left out on purpose

- Every answer is text with a header naming the repository, the ref and the commit; capped at
  `limits.answer_characters` (40,000 by default), with a note saying how to continue (`start_line`, `skip`, `path`).
- Left out on purpose: authors' emails (names only); file sizes in listings and renames in history (both make git
  fetch contents on a partial mirror); colour.

## 2026-10-24 · Repositories' guidance for agents (the author's request)

**Decision** (the author). A repository's rules for agents (`AGENTS.md`, `CLAUDE.md`, `.claude/rules/`, skills…) reach
an agent reading it through the server as instructions, the way a client loads them for a folder it is opened in. More
sources beside the repository's own: text in the configuration, files on the server's disk, and a folder of another
configured repository (`from`) — a company keeps its rules about a repository in its own repository. Read from the
default branch only; obeys `include` / `exclude`. Design in `dev/DESIGN.md`, "Repositories' guidance for agents".

**Why.** An agent outside the repository's folder loads none of its owners' rules, and those rules are what the
repository was written with. The default branch, because text handed to an agent as instructions can steer it, and any
branch can be pushed by anyone with access.

## 2026-10-24 · Groups of repositories by name, with exceptions (the author's requirement)

**Decision** (the author). A company has too many repositories to list: an entry can name a group —
`github: owner/prefix-*` (GitLab's groups alike) — resolved from the host on every sync (new repositories join,
archived ones leave), with `skip` (names or patterns) for what the pattern catches but shouldn't. The entry's settings
apply to every member. Milestone 2, with remote repositories.

## 2026-10-24 · Remote repositories before the docs site

**Decision** (the author). Milestone 2 is now remote repositories (mirrors, groups, Streamable HTTP); the docs site
follows as milestone 3.

**Why.** The target is a shared server over a company's many remote repositories; the reading built in milestone 1
serves it unchanged, and the site can publish the guide once that is true.

## 2026-10-24 · A history leaves out commits that changed only what is not served

**Decision** (the author). When a repository is served in part, `log` lists only commits that changed something
served, or nothing at all; `skip` counts what the agent sees. Commit messages stay as written.

**Why.** The refuting review showed a whole-branch history telling the activity on excluded paths (a commit
"Rotate secrets/…" touching only them). Messages are free text, so this narrows the leak rather than closing it — the
guide says so.

## 2026-10-24 · Guidance is announced by every answer, not given once a session

**Decision** (made while building; settled — the author asked Claude to choose). Every answer about a repository with
guidance starts with one line naming `read_guidance`; a short scoped rule rides with each answer about its paths; the full guidance is read
with `read_guidance`.

**Why.** The design said "the first answer in a session carries it" — but MCP keeps no session between requests
(protocol revision 2026-07-28: each request is its own exchange; the SDK builds a new connection object per request).
A server can't know what an agent read, and on a shared server it can't tell agents apart. One line per answer
(~40 tokens) works on every transport; real Claude Code read the guidance on its own in every conversation and
followed it. Kept over the alternative — guidance named only in the server's instructions — because an agent that
never reads the rules answers against them, and the rules are what a team wrote the guidance for; 40 tokens an answer
is the price of that.

## 2026-10-24 · Contents of an older commit are fetched on purpose, for served paths only

**Decision** (proposed at the session's start; settled — the author asked Claude to choose). When a tool needs
the contents of a file at a commit whose contents the mirror lacks, the server fetches exactly those contents from the
host first (`Mirror.ensure`), after checking each path against include / exclude, and then reads. The alternative —
answering "not in the mirror" — was safer but leaves agents stuck on every older commit.

**Why.** "Never fetched by a reading command" stays true: the reading commands keep `protocol.allow=never`; the fetch
is a separate, deliberate step that names the objects and checks their paths in one place. Measured on a public
repository: five real questions fetched 29 contents on top of the 190 the sync took, none of an excluded path. Kept
over answering "not in the mirror": reading code with its history is the project's first goal, and an agent stuck on
every older commit doesn't meet it; the safety that answer would buy is already held by the path check, which has its
test.

## 2026-10-24 · A mirror keeps every branch and tag unless `refs` narrows it; named from its URL

**Decision** (made while building). `refs` not given: every branch and tag (history without contents is cheap); the
default branch is always kept. `name` defaults to the URL's last part without `.git`. Mirrors live in
`~/.cache/repo-reader-mcp` by default — they can be rebuilt, so a cache folder — at `<name>-<digest of URL>.git`:
a URL change makes a new mirror instead of mixing two histories. The sync's status is a file beside the mirror, so
several server processes (one per person's agent over stdio) tell the same story.

## 2026-10-24 · With a token, no redirect is followed

**Decision** (found by a test while building). The token is an `Authorization` header set for the URL's host through
git's environment; git chooses its extra headers once per command and sends them with every request — after a redirect,
to the new host too. So with a token the sync sets `http.followRedirects=false`; a redirecting host fails the sync with
a message to give the URL it redirects to. Without a token nothing secret travels and git's default stays.

## 2026-10-24 · Attributes are never read from a commit

**Decision** (found while building). Every git call sets `attr.tree` to the empty tree. A bare repository reads
`.gitattributes` from HEAD; on a mirror that file may be excluded and absent (a diff failed), and anywhere it is text a
repository's authors write that changes how git reads it (diff drivers, textconv — already off by flags).

## 2026-10-24 · Blame on a mirror follows renames as far as the served files allow, and says where it stops

**Decision** (made while building; widened after the refuting review). Blame follows renames; for a rename with
changes git compares the file with every file deleted in that commit. The mirror fetches those when all are served and
follows the file into its old name (up to 8 hops); where one isn't served, blame reruns from that commit and says it
stopped there. A move without changes is followed by object id, reading nothing.

## 2026-10-24 · A mirror per configuration; mirrors share nothing

**Decision** (after the refuting review). A mirror's folder digest covers its URL, `refs`, `include` and `exclude`
(not the URL alone): two servers on one machine sharing the cache folder — or one configuration changed — would
otherwise read each other's branches and contents. A changed configuration refetches; the old mirror is left for the
operator to delete.

## 2026-10-24 · The refuting review's findings (all closed, each with a test that fails without its fix)

A served file replaced by a folder leaked the folder's excluded files into a diff (since milestone 1, local too); the
machine's `protocol.file.allow=always` let reading fetch; a tag of a tree made the sync fetch excluded contents; two
configurations shared a mirror; the machine's per-host `followRedirects` sent the token on; askpass and hooks ran with
the token in their environment; an unserved `.mailmap` broke every tool on a mirror; blame stopped at renames it could
follow, and failed on a path once a submodule; a contents id answered differently as a ref; a host's detached HEAD
left no default branch; a token over plain http and a URL with a query were accepted. Left as they are, noted: a
files-only diff on a mirror fetches the changed files' contents to count lines; fetches made for reading don't repack,
so packs pile up between syncs that move nothing.


## 2026-10-24 · Groups: listed by the host's API, addresses built by the server, archived ones leave

**Decision** (made while building, within the author's requirement). A group is listed by the host's API before every
sync. A member is named by its repository's own name (not `owner/name`): agents name repositories that way, and a
company's names are unique within its owner. A name already taken — by a repository listed one by one, or an earlier
group's member — keeps its first owner and the later one is left out, logged: listing a repository one by one is how a
member gets settings of its own. Archived repositories leave (as the author decided); forks stay (they are the owner's;
`skip` takes them out). Git addresses are built from the configured host and the listed path, never taken from the
listing; no redirect is followed and a next page must stay on the API — the token travels with these requests. The last
listing is kept on disk, so a restart serves at once and a host that can't be reached changes nothing. A group's
repository can't be a guidance source: a source should not come and go with a listing.

**Settled** (the author asked Claude to choose): **forks are left out** unless the entry says `forks: true` — in a
group like `acme/*` they are mostly copies of others' libraries: disk, sync time and answers about code the team doesn't
write; a fork the team works on is taken by `forks: true` or listed one by one. **No repository is left out for its
name**: two members of one group sharing a name (projects in different GitLab subgroups) are each named by their path
below the owner (`api`, `legacy.api`) — losing a repository silently is worse than a name that changes when its twin
appears, which only list_repos shows and the log says.

## 2026-10-24 · A mirror's digest includes the token's variable

**Decision** (made while building). A mirror's folder digest now covers the variable `token_env` names, beside the URL,
`refs`, `include` and `exclude`: a configuration without a token (or with another) must not serve what was fetched with
a token. Changing the variable refetches.

## 2026-10-24 · Streamable HTTP: stateless, JSON answers, a bearer token or a gateway

**Decision** (made while building). `--http [HOST:]PORT` serves at `/mcp` with no session kept and plain JSON answers —
what the protocol's newer revision expects, what gateways pass through, and what lets the server restart or run as
copies unseen. One bearer token, named by its variable (`http.token_env`), or `http.behind_gateway: true`; a non-loopback
address with neither is refused at start. The listening address is a command-line flag (where a deployment says it),
who may call is in the configuration. Per-person tokens and access per repository are later, with the author's server
instance (milestone 5).

## 2026-10-24 · The second refuting review's findings (groups and HTTP; all closed, each with a test)

An answer that wasn't HTTP (a broken status line echoing the token) or JSON nested too deep escaped as an exception: it
ended the background sync for good and printed the token — now every failure of a listing is a scrubbed listing error,
and a round that fails never ends the loop. Loopback addresses other than `127.0.0.1`, `localhost`, `::1` served with no
token and without the SDK's DNS-rebinding guard — now only those three serve open. A reverse proxy on the same machine
got 421 for its host name — with a token or a gateway, any host name is answered. `gitlab: group/**` didn't ask for
subgroups. A repository listed one by one and caught by a group was served twice, the copy ignoring the first entry's
exclude — now served once. A token over http to this machine went through the environment's proxy. A host's port
wasn't checked. A page sent a byte at a time held the listing — a page now has 60 seconds. A refresh landing in the
middle of a tool call broke it — a call now reads one set. A members file written by anything else was trusted — it is
checked again on load. A next page could hold `..`, and a host spelt differently in a next page was refused. A group
with `listed: false` served nothing — refused. Noted, not changed: two servers sharing a mirrors folder whose token
variables share a name but hold different tokens share mirrors (the docs say to give them different folders).

## 2026-10-24 · Search without an index: `git grep` over the served files, by name

**Decision** (made while building; the author asked Claude to go on). `search` runs `git grep` on each repository's
default branch, eight repositories at once; `grep` runs it on one repository at any ref. Git is given the served files
by name (in batches of 2,000; the list kept per commit, which never changes) — never a pattern of paths — so it reads
no file include / exclude keep out, and on a mirror never needs contents the mirror doesn't hold. The agent's pattern
reaches git after `-e` only. `grep` is git's, not `rg` / `find` / `ls` / `cat` as first designed: there is no checkout
to run them on, and `list_files` / `read_file` already do what `find` / `ls` / `cat` would.

**Why.** Measured on 18 real repositories: 0.2–0.4 s a search, 20 ms a grep — nothing for an index (Zoekt) to win at
this size, and an index is a second copy of the code with its own include / exclude to keep right. The earlier
platform's numbers (~80 repositories, 50 people) are where an index starts to pay; it waits until a deployment's
numbers ask for it.

## 2026-10-24 · Secrets: hidden in every answer, by rules of our own; credential files left out by default

**Decision** (made while building; the author asked Claude to go on). A filter of our own (`secrets.py`) — providers'
token formats, URL passwords, key material, values of settings named for secrets, passwords in prose — is the last
thing every answer and error passes through; a private key's block is hidden whole where the file is whole. A match
found only inside a hidden value is dropped, so searching can't confirm a guessed secret. Files named for credentials
are left out unless an entry says `serve_credential_files: true`. No switch turns the hiding off.

**Why.** Rules written here, not gitleaks itself: a dependency in another language for what thirty lines of patterns
do, and gitleaks finds secrets to report, while this hides them inline — leaning towards hiding, since a value hidden
by mistake costs a look at the host and a value shown costs a rotation. Central rather than per tool: a tool added
later can't forget it. No off switch: a switch is how a leak gets configured. Known limit, documented: a secret with no
recognisable shape, in no setting named for one, is not seen — `exclude` keeps such files out.

## 2026-10-24 · The third refuting review's findings (search and secrets; all closed, each with a test)

The oracle check re-ran the agent's regex in Python on the hidden line, so an alternation matching the gap a hidden
value left (`""|hunter2024`) confirmed a guess and read a secret out a character at a time — through grep, search and
log by message, and a pattern Python couldn't compile skipped the check. Now no agent pattern is matched again: a regex
never matches a line holding a hidden value, a plain text only where an occurrence is clear of the hidden spans
(found on the line as written), a commit whose message holds one isn't found by message; the answer is rebuilt as git
would have given it without the dropped lines (no `--max-count` before filtering, context around kept matches only),
so neither a missing match nor the lines around tell. A key written on one line in base64 (a kubeconfig), key lines in
diffs (the `+` counted as base64) and Redis-style URL passwords came through — hidden now (base64 runs without an upper
bound, `LS0tLS1CRUdJTi`, `hide_patch`, spans for URLs). A key marker inside code hid the rest of the file — markers
stand on their own lines and a block ends at the first line that isn't a key's. The credential rule made every
repository walk whole trees in list_files and whole histories in log — both use their fast paths unless include /
exclude are set. A command line too long crashed search for every repository — batches by size, and a failure to start
git is git's error. Hiding could push an answer past its limit — cut. Fewer false positives (prose, addresses,
`tokenizer:`), more credential names.

## 2026-10-24 · A repository's own guidance can be taken in part (the author's question)

**Decision** (the author agreed). `guidance.own` takes patterns as well as `true` / `false`: the repository's own
guidance files those patterns take, and no other. A repository's rules are written for the job its owners do — often
developing it (branches, pull requests, releases, reviews, a ticket tracker) — while the agents reading it through this
server may do another (analysing what the code does). All or nothing loses either the knowledge (architecture, how
events are sent) or the agent's attention (measured on a real client repository: 53 own files, ~90k tokens, the first
ones a coding agent's process rules). The operator picks; the server's own text can say which job applies.

## 2026-10-24 · An installation lives in its company's repositories; pipelab hosts the docs site only

**Decision** (the author). The server's instance for a company — its configuration, guidance, checks, deployment behind
its MCP gateway — lives in that company's own repository; nothing of it here. The author's pipelab serves the docs site
alone. Milestone 6 (a container image, a health endpoint, the guide's page on running behind a gateway) is proved by
such an installation; what it needs comes back here as general requirements with made-up examples.

## 2026-10-24 · The docs site at rrm.pipelab.dev

**Decision** (the author chose). Short and without a hyphen, as the author's other projects (`dtk`, `swm`). The first
address, `repo-reader.pipelab.dev`, answers `301` to it keeping the path — 0.1.0's PyPI metadata points there.

## 2026-10-24 · `/health` waits for the first sync, then stays ready

**Decision** (proposed, the author agreed). `503` until the first sync round since start is over, then `200` for good. A
gateway or an orchestrator sends no traffic to a server whose mirrors aren't made yet (a first sync of ~90 repositories
took ~100 s), and a host failing later never takes a serving server out: what was synced is still read. A restart over a
kept mirrors folder is ready at once. The answer says `ready` or `syncing` and nothing else — it is the one path served
without the token. The alternative, `200` whenever the process lives, would send agents to empty mirrors at every start.

## 2026-10-24 · The image: published per release only, its mirrors on a volume, nothing relaxed

**Decision** (made while building, on the pattern of the author's semantic-warehouse-mcp). The image is built and tried
on every change but published only for a tag `v*`, as the version and its commit, never `latest` — an upgrade is the
operator's choice. The mirrors go to `/data` through `XDG_CACHE_HOME`, so a configuration written for a machine works in
the image unchanged. git's `safe.directory` is not set to `*` in the image: it guards against a repository someone else
set up, and only the operator knows which mounted folders are theirs — the server names the problem and the way out
instead.

## 2026-10-24 · The fourth refuting review's findings (the image, `/health`; all closed)

A second agent tried ~15 ways around the token through `/health` (encodings, `//health`, absolute-form targets, dot
segments, JSON-RPC posted to it, upgrades): none reached the MCP app. Its findings, each closed:
1. Readiness computed at each probe went back to `503` after a restart when a group's new member wasn't mirrored yet —
   now an event set once (at start over a kept folder, or when the first round ends), never cleared; test with a member
   joining after the restart.
2. The guide's `--check` / `--sync` examples lacked the bearer token's variable, which the configuration requires —
   added, and said why.
3. A failed first listing left a ready server answering "No repositories are configured" — `list_repos` and the
   unknown-repository error now name the groups not listed yet, with the host's error; tests fail without each.
4. The access-log filter hid every request to `/health` — now GET and HEAD only; test.
5. "Nothing waits long" overstated: the limits are per git command and per fetch — reworded.
6. Perl was not wholly removed (`perl-base` is essential) and a derived image's `apt-get` needed `-f` — said in the
   Dockerfile, checked with a derived build.
7. The Compose healthcheck went through `HTTP_PROXY` — it opens with no proxy now; checked with a dead proxy set.
8. The published image was a second build never run, arm64 never at all — both platforms are now built and tried, the
   publish reuses their cached layers, and the published image is tried after the push.
9. The ssh advice was stricter than ssh (a Secret mounted `0440` with `fsGroup` works) and `--user` breaks ssh — both
   said.

## 2026-10-25 · A release: main first, the tag once CI is green

**Decision** (the author chose). A version goes to `main` first and waits for every workflow — the tests, the site,
the image on both platforms; only then is the tag `v<version>` pushed, which publishes the package and the image. A tag
pushed with untried changes could put a version on PyPI (a number never reusable) with no image beside it.

## 2026-10-26 · From a ticket to the code: `search_commits` and `list_refs` with `contains`

**Decision** (asked by a company applying it; generalised). A team writes ticket keys and pull request numbers in its
commit messages; "when did this ticket's work land, and in which release" is a question about the history the server
already reads. One new tool and one parameter, not two tools: `search_commits` (by message, across repositories, on
every branch and tag and HEAD — unmerged work included) and `list_refs(contains=…)` (git's own `--contains`, beside
`kind` and `pattern`). Each commit found says how it reached the default branch: on its first-parent line ("made on
it" — a squash, a rebase, a push, a fast-forward: the commit's own date), by the merge that brought it (its date), or
not at all. A ticket tracker (epics, sub-tasks) is another server's job: an agent joins the two. Deployments are not in
git: where a team deploys its default branch, the date it landed is when it went out; where it releases by tags or
branches, `contains` names them. Counts were dropped from the answer: an exact count would mean judging every match.

## 2026-10-26 · The fifth refuting review's findings (commit search; all closed or said)

A second agent tried to break the new paths with made-up repositories, and found three holes 0.2.0 already had:
1. **`main^{/text}` and `:/text` as a ref** searched commit messages: whether the ref resolved told whether a message
   matched — a 40-character token read out in 252 calls. Refs are now a name or an id with `~N` / `^N` steps: checked
   against a grammar (`check_ref`), then looked up only among `refs/tags`, `refs/heads`, `refs/remotes` or among
   commits and tags by id — two guards, each with its own test. The same closed reflogs (`main@{1}`), a stash, notes and
   refs fetched elsewhere (`refs/pull/*`): a stash is work never committed.
2. **The check of what a message holds could be slipped past**: its records were split by `\x01`, which a message can
   hold (and another commit's id between two of them marked that commit clean); a message longer than git's output
   read was judged by its start. Now NUL-delimited, in the order asked, and a message longer than is read counts as
   holding a secret.
3. **A history cut before it was judged** — by bytes of git's output or by the page asked for — let a commit left out
   (a secret in its message, or only paths not served) shift what was shown and the "more" note: a guess told apart by
   them at the real limits, with thousands of commits. Now the ids of every match are read first (refused whole past
   64 MB, never cut), judged a batch at a time only as far as needed, and only then is anything cut.

And in the new code, all closed: the landing line could be wrong on a long history (the first-parent read's cut was
unchecked); it named a merge a history hides; a subject or a path holding git's separators (`\x1e`, `\x1f`) forged a
line, hid a commit, or made a repository unsearchable — every history is now read NUL-delimited; HEAD was not walked;
replace refs were honoured (`GIT_NO_REPLACE_OBJECTS=1`); `since` / `until` were not checked. Said, not changed: a fast
forward and a "foxtrot" merge make git's first-parent line run through a branch, so a date there is the commit's own
(the guide says so); a commit that changed only a file named for credentials is listed when nothing else is excluded
(narrowing would read every commit's files — the guide says so, and `exclude` does it); a regular expression that
backtracks badly costs up to 30 seconds of git per repository (as in `search`); a tag of a tag is not listed.

The same agent then re-ran its cases against the fixes (all held) and broke the fixes themselves, four ways — closed:
a branch named like a commit's id (whole, or the 12 characters the tools print) took the id's place, as names were
looked up first — a whole id is now always an id, a start of one that is also a name refused; a commit dated far ahead
(`%cs` of five digits) stopped the new parser and emptied every answer after it — the date is no longer checked, the
NUL framing is; refusing a history matching more than 64 MB of ids was itself decided before the commits left out —
an oracle at about 1.6 million commits — so the ids now stream, read only as far as the commits kept need, in batches
growing to 6,400 (a long history no longer starts a git process per 200 commits), within a minute for the call; and an
id named any object in the store — a stash's commits, a commit amended away — so an id is read only when a branch, a
tag or HEAD has its commit. Said, not changed: in a repository served in part, "in `main`" without a date tells that a
merge not shown brought the commit, not which.

## 2026-10-26 · A GET of `/mcp` is answered `405`: no stream (0.3.1)

**Decision** (the author approved; asked by a company's MCP gateway, generalised). Streamable HTTP allows exactly two
answers to a GET of the MCP endpoint: open a `text/event-stream` for the server's own messages, or `405 Method Not
Allowed` — no stream here. The server is stateless and never sends anything unasked, yet the SDK, served stateless
with JSON answers, answered `200` and held an empty stream open until the client gave up (8 s, by curl's limit; a POST
took 2 ms). A gateway that probes or opens that stream for each backend waits on it. A small ASGI layer in front of the
SDK's app (`NoStream`) answers the GET `405`, `Allow: POST`, with a short JSON body; everything else passes unchanged.
It sits **inside** the bearer token: before the token, nothing is answered beyond `401`, not even that there is no
stream. The same change is made in the sibling server, under a parallel name. The SDK's own answer was not patched:
its newer-protocol path already answers `405`, and the next SDK may fix the older one — the layer then costs nothing.

## 2026-12-29 · Filter mirror files one tip at a time

On a first sync, keeping every (object, path) pair from every tip duplicates unchanged files across branches.
`Mirror._served_at` now yields pairs directly to `ensure`. Each path still goes through the same filter before
its content ID enters the set. The same content can occur at both an excluded path and a served path. Checking
only the first occurrence of an ID could miss a file the mirror should fetch.
