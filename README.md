# live-traces

Stream Claude Code sessions live to a
[Standard Environments](https://standardenvs.com/) workflow.

This plugin only calls `se workflow hook`. All logic lives in `se`. If `se` is
not installed or fails, hooks do nothing and exit `0`.

## Install

In your terminal (`se workflow` needs standardenvs 0.2.0 or later):

```bash
uv tool install standardenvs==0.2.0
se auth --url https://dev.standardenvs.com/api/ge
```

In Claude Code:

```text
/plugin marketplace add standard-envs/live-traces
/plugin install live-traces
```

In your terminal, inside your project:

```bash
se workflow connect <workflow id>
```

`se workflow connect` asks for your workflow-mapped API key in the terminal;
never paste a key into chat. The project file (`.se/workflow.json`) holds only
the workflow id and is safe to commit. Your key stays in your `se` config
folder, and the server URL comes only from your `se auth` login.

On a machine with no terminal prompt, `se workflow connect <workflow id> --key-stdin` reads the key from standard input.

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

- **Default (no env vars set):** one session is one run, ending when its lead
  session ends.
- **`SE_WORKFLOW_RUN` set (optional `SE_WORKFLOW_SEAT`):** every session using
  that run name joins one run across seats, CLIs, and restarts. Each session
  ends when it closes; the run ends at `se workflow done`. Use a new name per
  run.
- **`SE_WORKFLOW_LANE` (optional):** the lane folder the run goes in; `default`
  when not set. An empty value counts as not set.
- **`SE_WORKFLOW_ID` (optional):** the workflow id to use instead of
  `.se/workflow.json`. An empty value counts as not set.

Resuming a session reopens its run.

## Hook environment

Hooks run bare `se` from `PATH` with `PYTHONPATH=`, `PYTHONHOME=`, and
`PYTHONPYCACHEPREFIX=` cleared so a project cannot load its own Python settings
into the hook. `PYTHONUSERBASE` is left unchanged because clearing it can break
`pip install --user`.

## Turn it off

Run `se workflow off` to stop sending from this project for your user only
(`.se/workflow.json` stays; `se workflow connect` turns it back on). In Claude
Code, run `/plugin disable live-traces` or `/plugin uninstall live-traces`.

## If nothing shows up

Run `se workflow status` to see the connected workflow, the last batch sent and
when, and the last error. `se` must be on the `PATH` Claude Code uses for
hooks; if it is missing, hooks skip tracing silently and exit `0`.
