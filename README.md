# live-traces

Stream Claude Code sessions live to a
[Standard Environments](https://standardenvs.com/) workflow.

This plugin only calls `se workflow hook`. All logic lives in `se`. If `se` is
not installed or fails, hooks do nothing and exit `0`.

## Install

Use Python 3.12 or newer and [uv](https://docs.astral.sh/uv/).

Create a key under **Settings → API keys** in Standard Environments. It starts
with `ge-sk-`.

In your terminal (this README needs standardenvs 0.2.4 or later):

```bash
uv tool install standardenvs
se auth --url https://dev.standardenvs.com/api/ge
```

Enter that key when `se auth` asks for it.

In Claude Code:

```text
/plugin marketplace add standard-envs/live-traces
/plugin install live-traces
```

In Standard Environments, open **Evaluations → Workflows** and select **Create workflow**.
Enter a **Workflow name** and select **Create**. The setup panel shows the
**Workflow id** with **Copy id** and creates a key for the workflow. Copy the key
now; it is not shown again. You can create another key under **Workflow keys**
with **Create key**, or reopen the panel with **Setup** on the workflow.

In your terminal, inside your project:

```bash
se workflow connect "<workflow name>"
```

It takes the workflow's name as the Workflows page shows it, or its id. To trace
every project on this computer instead of one, and to show its runs under a name
of their own in the workflow:

```bash
se workflow connect "<workflow name>" --lane <name> --all-projects --cli claude-code
```

`se workflow connect` asks for your workflow-mapped API key in the terminal;
never paste a key into chat. The project file (`.se/workflow.json`) holds only
the workflow id and is safe to commit. Your key stays in your `se` config
folder, and the server URL comes only from your `se auth` login.

On a machine with no terminal prompt, `se workflow connect "<workflow name>" --key-stdin` reads the key from standard input.

Codex, Antigravity, Pi and Grok do not use this plugin. In your terminal, inside
your project, add `--cli codex`, `--cli antigravity`, `--cli pi` or `--cli grok` to
`se workflow connect`, once for each one you use. Codex asks you to approve the
hooks, Antigravity and Grok ask you to trust the project, and Pi loads them when it
next starts. See the in-app CLI guide for the rest.

Check the setup with `se workflow status --check`: it prints `Server check: ok` and
a Hooks line for each CLI.

A named run (`SE_WORKFLOW_RUN`) joins sessions only in one lane
(`SE_WORKFLOW_LANE`). Codex reads the run variables only when started with
`codex --no-daemon`.

## What is sent

The session's messages, tool calls, and tool results (including subagents),
along with the model, CLI version, token totals, estimated cost when known, and
the run and seat names. `se` sends updates in the background on session start
or resume, prompt submit, tool finish or failure, the end of a reply's tool
calls, turn end, subagent finish, and session end.

## What is masked

Before upload, `se` masks exact secret values you have registered, known key
and token shapes (provider keys, OAuth tokens, JWTs, bearer tokens, private
keys), and values under sensitive JSON keys (passwords, cookies, authorization
fields). The server masks batches again when storing them. Masking cannot catch
every secret or personal detail; only connect workflows you may share.

## Where a run starts and stops

With standardenvs 0.2.0 or 0.2.1, sessions are still traced, but the agent is
not told to run `done` and your next prompt does not start a new run.

- **Default (no env vars set):** a run is one piece of work.
  `se workflow done --cli claude-code` ends it; what the agent still writes in
  that turn is added to it, and your next prompt starts a new run. When sending
  is on for a connected lead session outside a named run, the `SessionStart`
  hook instructs the agent to run `se workflow done --cli claude-code` when the
  work is finished or you say to stop (not before and not after every answer).
  If nobody runs `done`, ending the lead session closes its run.
- **`SE_WORKFLOW_RUN` set (optional `SE_WORKFLOW_SEAT`):** every session using
  that run name joins one run across seats, CLIs, and restarts. The
  `SessionStart` hook does not tell those sessions to run `done`. Each session
  ends when it closes; the run ends at `se workflow done --cli claude-code`.
  Use a new name per run.
- **`SE_WORKFLOW_LANE` (optional):** the lane the run goes in, ahead of one saved
  with `se workflow connect --lane`; `default` when neither is set. An empty value
  counts as not set.
- **`SE_WORKFLOW_ID` (optional):** the workflow id to use instead of
  `.se/workflow.json`. An empty value counts as not set.

Without `done`, resuming a session reopens its run; after `done`, resuming
leaves it closed until your next prompt.

## Hook environment

The hooks run bare `se` from `PATH` with `PYTHONPATH=`, `PYTHONHOME=`, and
`PYTHONPYCACHEPREFIX=` cleared. `PYTHONUSERBASE` is kept because clearing it
can break `pip install --user`, so a project that can set it can still affect
`se`. `SessionStart`, `UserPromptSubmit` and `Stop` pass `se`'s stdout to Claude
Code. `SessionStart` prints the run-end instruction, and the other two print a
notice when the server refuses the key. Every other event discards stdout, and
every event discards stderr.

## Turn it off

Run `se workflow off` to stop sending from this project for your user only
(`.se/workflow.json` stays; `se workflow connect` turns it back on). Once
tracing is off at any point of a Claude Code or Codex turn, nothing more of
that turn is sent, sub-agents included. After you turn it back on, sending
resumes with your next prompt. In Claude Code, run `/plugin disable
live-traces` or `/plugin uninstall live-traces`.

## If nothing shows up

If the server refuses the key, or the workflow was deleted, Claude Code says so
once in the chat, at your next prompt or turn end. The notice goes to you, not
to the model.

Run `se workflow status` to see the connected workflow, the last batch sent and
when, and the last error. `se workflow status --check` also asks the server about
the key and workflow. `se` must be on the `PATH` Claude Code uses for hooks; if
it is missing, hooks skip tracing silently and exit `0`.
