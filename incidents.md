# Incidents: what broke, why, and what keeps it from coming back

These come from the systems in this repository. Each one has a root cause I confirmed and a fix that shipped. Where a guard was planned and not yet applied, I say so.

The five stories below are the ones I tell in interviews. The table after them lists more.

## 1. The model that died quietly and kept billing

**System:** [strategic management platform](01-strategic-management-platform.md).

**Problem.** For 11 days the free middle tier of the LLM cascade was dead, and every escalation fell through to the paid provider. The only visible symptom was credit running out faster than expected. Around the same time, Groq removed two Llama models, and the chat showed a "saturated" message on every first turn, which made a retired model look like temporary congestion.

**Root cause.** NVIDIA retired the model behind tier 2 and started answering HTTP 410. My cascade paused a tier only on timeouts, so it treated the 410 as an ordinary answer and moved on to DeepSeek every time. I found it while measuring latency for something else: the call log had zero NVIDIA chat calls after August 19. A second problem made it worse. A production environment variable overrode the model name in the code, so a measured decision lived in a fragile place, and the first replacement was itself retired on September 14.

**Fix.** A 404 or 410 now pauses the tier like a timeout and names the model in the log. I chose each replacement by measuring live candidates on the real request shapes (Spanish JSON extraction and a 120,000-character document). One fast candidate answered a greeting in 0.8 s and invented a value during extraction, so I rejected it. The chat error card now shows the server's real error text.

**Guard.** A probe compares every model name in the code against the provider's live catalogue every 6 hours and turns the health panel red with the dead name. A test blocks known-dead model names, and two tests pin "404 or 410 pauses the tier", both verified red against the old code. It caught three more retirements, the last on December 8. While measuring that replacement I found that the new model's default reasoning consumed the token budget and cut the JSON, so reasoning is now switched off for that lane.

## 2. Nine days of green runs on a broken service

**System:** [self-organizing inbox](03-self-organizing-inbox.md).

**Problem.** Meeting minutes stopped reaching Drive and the knowledge base. The n8n flow ran every minute and every run was green.

**Root cause.** The service container had no init process. Git child processes started by the web server finished and were never reaped. 38,463 zombie processes piled up between late October and November 11, the service user ran out of process slots, and `git fetch` failed with "cannot fork". The service answered HTTP 500, and the 36 n8n nodes that call it were set to continue on error, so a 500 looked like success. My first suspect was a Drive shortcut to a 2.4 GB folder of drone video that had landed in the inbox just before the first failure. I ruled it out by showing the service failed the same way with the inbox empty.

**Fix.** `init: true` in the compose file, then I recreated only that container. The server was shared with other systems, so I diagnosed read-only through the n8n API and the web console and touched nothing else. The backlog was reprocessed the same day. The next container I built (the Hermes chat service) shipped with `init: true` from the start.

**Guard.** A one-line zombie check by parent process, and the written rule that a green orchestrator run proves nothing about the service behind it. The real guard is alerting on the HTTP status: a health endpoint with the last successful run, an alert cron, and n8n nodes that stop on error. That plan is written and was not yet applied.

## 3. Yes is an action

**System:** [strategic management platform](01-strategic-management-platform.md), multichannel agent.

**Problem.** On the agent's first real day with the CEO, it offered to assign a task. The CEO replied "Sí". The agent said it had registered the task. A database check found it in no table. In the same session the agent produced a realistic two-step confirmation token without calling anything, and looped proposing the action again.

**Root cause.** The router matched tool patterns against the current message only. "Sí" has no verb, so the turn went to the chat lane, which has no tools, and the model made up the outcome. The second bug: the prompt that explains how to call the tools was injected into messages that reach every lane, including the one with no tools, so the model imitated a token. Weeks later the same gap showed up differently: when the agent lacked a tool for some data, it invented a plausible company policy to explain why it could not answer.

**Fix.** The router reads the previous assistant turn. A clean confirmation ("sí", "dale", "de una", "listo") after an offer to act goes to the tools lane, and every word must be assent, so "sí, pero mejor..." approves nothing. Tool instructions are injected only into the request that has tools. The tools-free lane must say it cannot act. The agent's tool index now lists what is out of its reach and why, and an anti-invention rule travels inside every index response. In December I closed a last-resort fallback that still told the model it could create a task, and added an output gate that marks any first-person action claim with no matching row in the action ledger.

**Guard.** Tests with the real phrasing, a wiring test that keeps tool instructions out of the tools-free lane, and a test that fails if the anti-invention rule is removed. I put that rule in code because the container prompt lived outside the image and would be lost on a rebuild. The asymmetry is documented: erring toward the tools lane costs seconds, erring away from it makes the CEO believe something happened.

## 4. Green tests and a dashboard that would not render

**System:** [strategic management platform](01-strategic-management-platform.md).

**Problem.** The CEO opened the dashboard and got "Minified React error #310". The whole app was down while 3,932 tests were green. Earlier, the deploy gate had once passed after running zero tests, and an audit later found that a build rejected by the gate could still reach production.

**Root cause.** A `useState` sat 66 lines below an early `return null`, so the component ran 16 hooks when closed and 17 when open. None of the Python tests executes React, and the Playwright gate only measures screens that render. The zero-test pass happened because pytest was missing from the runtime image and the gate only looked for the word "failed". The rejected-build path existed because the gate tagged the image `latest` before testing it, and the service is pinned to that tag, so the night watchdog's forced restart could pick up the rejected build.

**Fix.** I moved the hook above every return. The gate now requires measured values: exit code 0, 100%, and a counted zero failures, or it aborts. Builds are tagged as candidates and promoted to `latest` only after every check passes. Before restarting, the watchdog checks that `latest` is the image already being served, and alerts instead of restarting if it is not.

**Guard.** A syntax-based test that fails on any hook after a return. The probe had three bugs of its own, including one that made it see zero components, and its own tests caught them. Final validation: I re-introduced the real bug on a copy and watched the probe point at the exact line. The watchdog change came with 13 tests, including tests that it does not over-block.

## 5. Backups that looked fine and were empty

**System:** the shared server behind the [strategic management platform](01-strategic-management-platform.md) and other systems.

**Problem.** In July a reliability audit found the production database had no backup, and the first real backup attempt failed. In November, while building a full off-server copy at the owner's request, I found the server's own nightly database dumps had been producing empty files since October 18.

**Root cause.** Both times it was the same thing: the `vector` extension was registered in PostgreSQL while its library was missing from the Postgres image, so `pg_dump` could not run. In July a legacy table could not even be counted or dropped.

**Fix.** In July I reinstalled the library temporarily, salvaged 81 rows into plain types, dropped the legacy table, and set up a nightly `pg_dump` that checks `gzip -t` and a minimum size before writing a "backup done" marker, with 14 daily and 8 weekly copies. In November I built an off-server backup to the owner's PC: twice a day it pulls full database dumps, hot copies of the SQLite databases (n8n, the agent, uptime monitoring) and incremental tar archives. It reinstalls the missing library when needed. Every file is SHA-256 verified, and a run counts only if everything matches. The first full run was 8.94 GB in 10 minutes.

**Guard.** I test every restore. The November restore into a throwaway Postgres matched 32 of 32 checksums and restored 104 tables, with the knowledge graph exact, vector search working and 11,189 RAG chunks present. The test also caught a trap: the RAG data lives in its own schema, so a comparison limited to `public` makes a good copy look empty. Comparisons now cover every schema. The backup ran 13 good copies in a row through December 1.

## More incidents

| System | Symptom | Root cause | Fix |
|---|---|---|---|
| Management platform | The agent drifted to a model nobody chose, and actions never ran, for about three months | Credit ran out, a key died, and silent failover hid both; actions timed out at 15 s against 18 to 20 s of latency; config owned by root | Measured latency, 90 s action timeout with an honest "nothing was executed" error, ownership fixed, loud failover |
| Management platform | One request hung for more than 50 minutes | An HTTP timeout measures gaps between bytes, so a slow trickle never trips it | A real wall-clock cap in a thread on every provider |
| Management platform | Document search went blind for hours | The provider retired the embedding model | A self-hosted second embedding lane chosen by a 110-question benchmark; each chunk is stamped with its model so vectors from different models are never compared |
| Management platform | A risk analysis stuck on "ERROR" | A reasoning model spent its whole token budget thinking and returned 200 with empty content; truncated answers were cached | Empty counts as failure, retry with thinking off, an honest 503, and truncated responses are never cached |
| Management platform | Chat replies over the 10 s cap under load | The RAG corpus was rebuilt inside the user's turn when its cache expired | Serve the old corpus while a background thread refreshes it, and warm it at startup |
| Management platform | The risk matrix returned 500 for 11 days | An ORM column was declared before its migration ran, and the migration lived inside an edit handler nobody called; the guard only scanned functions with a certain name | Migration moved to startup; two tests now detect DDL by what a function does |
| Management platform | HTTP 500 on an unrelated `UPDATE` | An exception around SQL returned without rollback and poisoned the session; 17 tests mocked the loader | Rollback in every `except` around SQL; tests run real SQL against the real schema |
| Management platform | Near miss: documents one hour from being wiped | With the embedding provider down, a delete-then-insert committed with zero inserts | A guard where the damage happens aborts when there is something to lose; the classifier now fails closed |
| Management platform | The cash panel showed zero, then counted loans as cash | Tables cleared by a reset had no rebuilder; founder loans were added to liquidity; monthly spend was a hard-coded guess | A rebuilder with its own trigger, debt moved to obligations, burn from real months or "no source" |
| Management platform | JSON cut at 90% read as zero items; titles cut mid-word | Output budgets set without measurement; about thirty places truncated text by length | Raise the budget when a field is added, a declared rescue for partial lists, and a rule that no text the CEO reads ends mid-word |
| Management platform | Brand fonts missing for a week, then Google sign-in failed | A new Content Security Policy blocked Google Fonts and the Identity directives | Vendored 32 font faces and opened the required directives |
| Management platform | Tasks due today counted as overdue after 7 PM | `date.today()` in a container running on UTC | One Colombia clock helper and a syntax sweep that found 54 calls in 24 modules |
| Management platform | Risk of freezing the single-worker app | An `async def` endpoint (added through the CEO's Codex channel) held a row lock during a Google call of up to 45 s | Plain `def`, a 5 s lock timeout, and a 409 on lock conflict, measured in a Postgres rehearsal |
| Management platform | The agent gateway port answered from the internet | Docker publishes ports through NAT, so INPUT firewall rules never see that traffic | Rules in the `DOCKER-USER` chain, verified closed from an outside machine |
| Management platform | The agent's Google Workspace tools failed since April | The third-party MCP package reads credential files and ignores the environment variables (found by reading its source) | Credential files written to the persistent volume and verified with real Gmail, Calendar and Drive calls |
| Management platform | "Send all" emailed drafts the owner had rejected | The count came from the browser and the server sent every pending draft | The client sends the exact list of IDs and the server sends only those |
| Management platform | A third party's document could change the company's bank account | No check that the tax ID in the document belonged to the company | Tax ID ownership check; bank and legal-representative fields enter only as proposals |
| Management platform | The deploy gate failed at random | A flaky test was red in 13 of 15 isolated runs | Fixed, then three consecutive full suites green |
| Management platform | Local edits had no effect on test results | On Windows, `ln -s` in Git Bash silently makes a full copy | A directory junction, and a rule to check links before suspecting the code |
| Hermes agents | A member's chat failed on every message | Hermes paused a session after restarts mid-reply | Open a new session and replay the history once; restart only what changed |
| Self-organizing inbox | A legal document was filed twice and replaced itself | A browser upload was retried after a storage warning | Cleanup of files, links and manifest, and a rule to check for the row before any retry |
| Committee deck pipeline | My own fix to a redaction filter could let a change skip code review | A sensitive label deleted up to 4,000 characters below it, so the review router saw almost nothing and could class the change as "rules only" | Block-based redaction; if anything is removed, the change can no longer route as "rules only"; 353 tests |
| El Buscador | Agent sessions ignored the project rules | Windows turned the symlinked rules file into a 22-byte stub | Fixed in two governance changes; 14 local branches pushed and 7 pull requests merged |
| Project Lab | `lab stop` could kill the wrong process | The process was identified by port only | Kill only when the PID, the pid file and the process start time all match |
| BIM pipeline | Neighbouring buildings rendered black | Coplanar roofs, wrong winding and self-intersecting footprints | Height sort, spatial-index subtraction and footprint reorientation |
