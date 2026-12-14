# Side Ask · DSH Side Branch

[![npm version](https://img.shields.io/npm/v/dsh-side-branch?label=npm&color=4D6BFE)](https://www.npmjs.com/package/dsh-side-branch)
[![npm downloads](https://img.shields.io/npm/dm/dsh-side-branch?label=downloads)](https://www.npmjs.com/package/dsh-side-branch)
[![License](https://img.shields.io/github/license/wucl12/dsh-side-branch?label=license)](LICENSE)
[![DSH](https://img.shields.io/badge/DSH-0.1.5%20%E2%86%92%200.3.0-4D6BFE)](https://github.com/deepseek-ai/deepseek-harness)

English | [简体中文](./docs/README.zh-CN.md)

**Quote any passage in the main session and ask about it in a read-only branch in the right sidebar. The answer streams there — and never enters the main session's model context.**

You know the moment: the agent is mid-refactor and you just want to ask "where else is this function used?" — without the main session remembering the question, and without re-processing a long, expensive context for a side query.

- Ask about the current conversation without adding a token to it.
- Point the branch at a cheaper model while the main session keeps the expensive one.
- Let a long task keep running, and ask something unrelated on the side.

```bash
dsh plugin --profile web add dsh-side-branch
# then restart DSH — client plugins load at startup; refreshing the browser is not enough
```

`--profile` should be the profile you actually run (`web`, `desktop`, …). Requires Node.js ≥ 20 and `pnpm` on your `PATH`.

> **Written by the agent itself.** Every line of code in this repository was written by DSH in real sessions. The author's part was the workflow: setting the direction, reviewing the plans, and verifying the behaviour by hand. See [How this was built](#how-this-was-built).

<p align="center">
  <img src="assets/panel-answering.png" alt="The branch streams its answer in the right sidebar" width="700">
</p>

## What makes it different

**The answer never comes back.** The host never writes the branch's output into the parent session. What you ask in the branch stays in the branch — the main agent will not suddenly "know" what you discussed on the side.

**It cannot touch your files.** Read-only is enforced when a tool is *called*, not by hiding tools from the prompt. `ctx.tools.guard()` passes six side-effect-free tools (`read`, `glob`, `grep`, `web_search`, `web_fetch`, `lsp`) and refuses everything else. Because the tools stay in the prompt, the branch's prompt prefix is byte-identical to the main session's, so it keeps hitting the parent's prefix cache — measured 97%–98%, which is what makes a side question nearly free. Why it works this way, and what it costs, is in [`docs/TECHNICAL.md`](docs/TECHNICAL.md).

**It follows the main session.** Every follow-up rebuilds the branch from the main session's latest settled turns and replays the branch's own earlier questions and answers into it. A turn the main session just finished is already visible; something you asked three rounds ago is still remembered.

**You can inspect what it was given.** Expand *Inherited from the main session* to see, turn by turn, what the branch actually received — plus the preamble injected into its prompt, verbatim.

## Install

```bash
# npm
dsh plugin --profile web add dsh-side-branch

# or straight from GitHub
dsh plugin --profile web add github:wucl12/dsh-side-branch
```

Use the profile you actually run (`web`, `desktop`, …). **Then restart DSH** — client plugins load at startup, and refreshing the browser is not enough.

Prerequisites: Node.js ≥ 20, and `pnpm` on your `PATH` (`dsh plugin` forwards to pnpm).

Also available from a marketplace — [dsh-market](https://github.com/dsh-market/dsh-market) and the [awesome-dsh-plugin catalog](https://awesome-dsh-plugin.com) both list it.

> 🤖 **Prompt for AI agents:** if you are the agent installing this plugin or reading its source, read [`AGENTS.md`](AGENTS.md) first — it carries the hard constraints, the architecture, and the installation guide.

## How to use

1. **Ask via selection:** select text in the main session and click **Quote and ask** — on DSH 0.3.0 it sits beside DSH's own **Quote text** in the selection pill; on older hosts it is the floating entry above the selection. The branch opens in the right panel with the passage quoted. That passage is recorded with the round as a collapsible quote block, and the composer's quote slot clears itself so the next question starts clean.
2. **Quick entry:** the `↗` button to the right of the main session's input opens the panel directly (can be disabled in settings).
3. **Independent settings:** inside the panel you can give the current branch its own model and reasoning effort, without following the main session.

<p align="center">
  <img src="assets/selection-entry.png" alt="Select text in the main session to open the branch" width="700">
</p>

<p align="center">
  <img src="assets/sidebar-guide.png" alt="The Side Ask entry in the right sidebar guide" width="700">
</p>

## Compatibility

| DSH | Status |
| --- | --- |
| `0.1.5-rc.2` | ✅ verified |
| `0.1.7-rc.2` | ✅ verified (archive gate) |
| `0.2.0-rc.2` | ✅ verified — loads, `/side-branch` routes register, panel exercised by hand |
| `0.2.1-rc.3` | ✅ verified — loads, `/side-branch` routes register and answer (200 / 405 + `Allow`), and the served client bundle carries the scoped quote entry |
| `0.3.0-rc.2` | ✅ verified — loads with no console errors, routes are authenticated at the webserver layer (GET/POST `/settings` 200, PUT 405, no credentials 401), both selection buttons appear side by side, quote → panel → streaming → recorded quote/cleared slot, scroll follow stays paused after wheel-up and resumes at the bottom, re-fork keeps the main-session and side-history markers without re-injecting the notice, and stopping a streaming answer keeps the session so an immediate follow-up answers on the same `conversationId` (no `/close`, no "new segment" divider) |

The version-dependent seams (the archive gate, `unarchiveSession`, the route-auth change and the selection-actions slot) are feature-detected at runtime rather than compared by version number, which is why one published version serves all five. Details in [`docs/TECHNICAL.md`](docs/TECHNICAL.md).

On DSH 0.3.0+ the plugin registers **Quote and ask** in the official selection pill next to DSH's **Quote text** (the `conversation.chat.selection-actions` slot) and hides it in right-sidebar embedded conversations; the old floating entry is used only when that slot is unavailable. The floating entry added in `0.2.2` needs the conversation-surface markers DSH renders around a session's body (`[data-conversation-content]`, or `[data-conversation-scroll]` on older hosts); where neither is rendered it stays hidden rather than guessing — everything else in the plugin is unaffected.

## Security & limitations

* **Read-only boundaries:** "read-only" here means **no system side effects** (no writing files, no running commands). `web_fetch` / `web_search` still have network access, and `read` can read any file the process can. The allowlist is hardcoded and cannot be relaxed through settings.
* **What the branch can see:** it is rebuilt from the main session's **latest settled turns**, so a turn the main session has finished follows along automatically. A turn it **has not finished yet** is not visible (the cut is the last `turn/end`) — but **quoting it by hand is unaffected**: the limit is on seeing it automatically, not on being able to quote it.
* **Rebuilds leave session records:** each rebuild creates a new side-session record, and the platform has **no API to delete a session**, so records accumulate. They are reclaimed by an orphan sweep at plugin startup, which logs what it deleted. While two instances share the same `DSH_HOME` and run at once, that sweep skips entirely — a second DSH never has its live branches deleted.
* **The context ceiling is a refusal:** on reaching it the plugin refuses the turn and asks you to clear; the oldest turns are never silently dropped. The `used` figure it reports is an **estimate**, so it will not match the real usage once a turn settles.
* **Cache hits are measured, not guaranteed:** 97%–98% is a measurement, not a promise — the platform may replace the system node in place on the branch's first step, invalidating the cache from token 0 on. And hitting the cache does not mean those tokens stop occupying the context window.
* **PTC mode:** if the main session uses the `ptc` preset (a code-execution-only tool surface), the branch falls back to plain text Q&A, because `run_code` is always refused.

## How it compares

Side-chat plugins here differ mainly in where the answer ends up and what the side session is allowed to do.

| | **Side Ask** (`dsh-side-branch`) | [`dsh-sidebar-qa`](https://github.com/ChenRuoT/dsh-sidebar-qa) | [`dsh-selection-toolbar`](https://github.com/suiyideali/dsh-selection-toolbar) |
| --- | --- | --- | --- |
| Where the answer ends up | A separate branch; the host never writes it back | A separate DSH session | **The current conversation** — the selection is sent as a user message |
| Tool access of the side session | Six side-effect-free tools; writes refused when called | Not stated in its README | Same session, so the full tool set |
| Sees the main session's newest settled turns | Every follow-up (forced rebuild) | Optional — full inherit / summarize / truncate | Yes — it is the same session |
| Nested follow-ups / follow-up history tree | No | Yes | No |
| Runtime dependencies | none | none (since 1.0.0) | — |

> The other two columns are what those projects' public READMEs said at the time of writing, and may have moved on since. One row is deliberately a loss: `dsh-sidebar-qa` does nested follow-ups, this plugin does not. The table is here to help you choose, not to rank anyone.

## How this was built

I'm a C# programmer. I had also built a few C# plugins the old way — read the docs, poke at an API, keep what runs. DSH was a different world. I didn't know what language its plugins were written in, how the runtime started, or where the files were supposed to go. A few days in, I had not set out to build a plugin. What I had was a pile of small questions with nowhere to go: what is this "gate" for? Why does this line check a version number? Could you give me a smaller example of what you just wrote? None of them was clever. They were how I read what DSH had made.

Those questions have two problems. Away from the conversation that produced them, they stop making sense. Inside the main session, I don't want an explanation I need for one minute to be carried into every later turn. What I wanted was closer to raising a hand in class: ask, listen, sit down, and let the teacher continue without the question taking up the board.

I looked at the side-chat plugins that already existed. One was bigger than what I needed, like hiring a housekeeper to pass a message. One reached into DSH's internals and would come apart on the next upgrade. Another could follow up, but by the third question it had forgotten the first. So I tried an experiment: DSH would write the plugin and I would not write code. I did read code, often with DSH explaining it to me; I just never wrote any. My job was to decide what it should be like, read the plans, use the thing, and stop when something felt wrong. That working agreement became [`AGENTS.md`](AGENTS.md).

The first version appeared on 25 September 2026. Two days later the branch was rebuilt on every follow-up, because a branch that cannot see what the main session just learned is close to a search box. DSH kept updating and the plugin kept following. A good part of that work was filling seams left by the updates. DSH 0.1.7 gave "archived" a second meaning — an archived session could no longer run — and this plugin hides its sessions by archiving them. DSH 0.3.0 removed the route hook the plugin used for authentication, and put its own "Quote text" button where our floating entry had been. The first showed up as every question being "blocked by security policy"; the second as every `/side-branch` request returning 400 and two quote buttons sitting on top of each other.

These things rarely announce themselves in a code review. They arrive as a quiet "wait": Why is only the last paragraph of this answer here? Why is the panel still empty? Why was this question blocked? I wrote down the page, the steps and what I had expected, and handed it back. DSH found the cause, fixed it, and added the lesson to the agreement. Some of the decisions behind those fixes look small and are not: read-only could mean hiding tools from the prompt, or it could mean refusing them when they are actually called. We chose the second, because the first changes the branch's prompt prefix, makes it differ from the main session, and loses the cache. Choices like that are written up in [`docs/TECHNICAL.md`](docs/TECHNICAL.md).

What's left for me is part product, part quality control. Generation takes minutes; deciding what deserves to stay is where the hours go. Sometimes it is a sentence that reads wrong. Sometimes it is opening the browser console and finding an error the page had swallowed. So the repository now has 184 host assertions and 92 client-side runtime checks. The client check actually runs the browser half and feeds it stream events of the real shape; when we wrote the first one, we broke a copy of the code on purpose to make sure the check would fail. A check that can only pass is not a check.

The 0.3.0 selection entry came out of the same loop. DSH now has its own "Quote text" action, in the place our floating button used to occupy. The host exposes a slot for other actions, so "Quote and ask" moved into the official pill beside it, and hides itself inside embedded conversations in the right sidebar, since those are not the main session. That felt like a better answer than competing for the floating position. The route-auth change was quieter: the old hook was gone, and every `/side-branch` request answered 400 until the plugin moved to the host's new seam.

There is no line of this plugin I wrote by hand. I ask questions, make calls, say "that isn't right", and look again in the next version. Generating it takes minutes. Deciding that it should stay takes longer. That slower part is what got the plugin to 0.3.0.

## Documentation

* [简体中文](./docs/README.zh-CN.md): the same overview in Chinese.
* [`docs/TECHNICAL.md`](docs/TECHNICAL.md): full technical reference — prefix-cache mechanics, the read-only enforcement pipeline, PTC behaviour, and every known limitation.
* [`AGENTS.md`](AGENTS.md): the architecture contract and hard constraints the agent worked from.
* [`SECURITY.md`](SECURITY.md): security commitment scope and vulnerability reporting channels.
* [`docs/CHANGELOG.md`](docs/CHANGELOG.md): release history.

## License

[MIT](LICENSE)
