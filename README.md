# Reactor Engineering

![A robot runs inside a glowing core while a chain reaction spreads around it](hero.png)

A small loop that keeps an AI agent working toward one goal.

It finds the next action, does it, has a second agent check it, writes a receipt, and goes again.
When something needs you, it parks that item and takes the next one.

One Python file. Nothing to install except an agent you already use.

## Start

You need Python 3.9 or newer on macOS or Linux (on Windows, use WSL), and one agent command: Claude Code, Codex or Hermes.

1. Get the code:

       git clone https://github.com/destrynewiger/reactor-engineering.git
       cd reactor-engineering

2. Answer five questions:

       python3 reactor.py init

3. Turn it on:

       python3 reactor.py run

4. Later, look at what it did and what waits for you:

       python3 reactor.py status

5. Say yes or no to a parked item:

       python3 reactor.py approve 7 "keep it under 50 words"
       python3 reactor.py drop 8

Stop it any time with `python3 reactor.py stop`.

## The two gauges

- **k** is how often the chain continues without you. At 0.90 you get about 10 actions per touch. At 0.99, about 100.
- **yield** is how often the work passed the check. High k with low yield is busywork. Fix the charter, not the loop.

## The three lights

Set these in `config.json`.

- **Go** (`allow`): starts as `read` and `write` (files in the work folder).
- **Park**: everything that is in neither list. Starts as `send` and `post`. It waits for your yes.
- **Never** (`never`): starts as `pay`, `delete` and `login`. You do these yourself.

**The lights are a plan, not a lock.** The agent labels its own actions, and it can label one wrong.
The real lock is the tools you hand it. The default setup gives Claude Code file and search tools only, so it cannot send, buy or run commands.
Add a tool only when you are ready for the agent to use it.

## Limits that ship on

25 actions a day. 30 minutes per action. 2 tries per action. It shuts down after 4 failures in a row.
A message or post never retries by itself, because the first try may already be out.

## Use a different agent

Every command must read the prompt from stdin. Change `finder_cmd`, `worker_cmd` and `checker_cmd`.

Codex:

    "finder_cmd":  ["codex", "exec", "--skip-git-repo-check", "--sandbox", "read-only", "-"]
    "worker_cmd":  ["codex", "exec", "--skip-git-repo-check", "--sandbox", "workspace-write", "-"]

Hermes (limit its toolsets, because it can have many):

    "worker_cmd":  ["hermes", "chat", "--query-file", "-", "--oneshot", "--toolsets", "file,search"]

A good trick: use a different model for `checker_cmd`. Two models make different mistakes.

## Keep it on

    python3 reactor.py service

This writes a service file for launchd (macOS) or systemd (Omarchy, Ubuntu, Mint) and prints the one command that starts it.
Any old laptop works, because the model runs elsewhere. Turn sleep off.

## Safety

- Run it on accounts and computers that you own.
- Do not put passwords or keys in the charter or the work folder.
- Private data, untrusted web pages and a way to send things out: give one agent two of these, never all three.

## Files

`CHARTER.md` is your goal and rules. `config.json` holds the limits. `state/receipts.jsonl` is the full history. `work/` is where the agent works.

## Status

Version 0.1. Tested with a simulated agent. If it breaks with yours, open an issue and paste the last lines of the output.

## More from me

[Agent Screen](https://github.com/destrynewiger/agent-screen) shows every computer in your agent fleet on one page.
[OpenAgenticOS](https://github.com/destrynewiger/OpenAgenticOS) is a local dashboard for the agent tools on your machine.
[Goldfish](https://github.com/destrynewiger/goldfish) remembers which project you were in, on every computer.

MIT license.
