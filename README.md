# Reactor Engineering

![A robot runs inside a glowing core while a chain reaction spreads around it](hero.png)

A small loop that keeps an AI agent working toward one goal.

It finds the next action, does it, asks for a separate check (sometimes from the same model), writes a receipt, and goes again.
When something needs you, it parks that item, gets it ready, and takes the next one.
It starts each job on the cheapest model that is good enough.

One Python file. Nothing to install except an agent you already use.

**New here? [Read the story with the big pictures](https://alex941640.substack.com/p/why-do-ai-agents-stop-and-the-nuclear).** It takes 7 minutes.

## Start

You need Python 3.9 or newer on macOS or Linux (on Windows, use WSL), and one agent command: Claude Code, Codex or Hermes.

1. Get the code:

       git clone https://github.com/destrynewiger/reactor-engineering.git
       cd reactor-engineering

2. Answer five questions:

       python3 reactor.py init

   Example answers, with a copy of your project in `work/my-agent`:

       A stranger can install and start the agent in my-agent/ with only its README.
       The number of OPEN lines in my-agent/SNAGS.md. Target: 0 after every README step is checked.
       A list of steps that do not match the code. A corrected README.
       Never change any file in my-agent/ except README.md and SNAGS.md.
       Take the shorter one.

3. Turn it on. This calls your agents again and again, and that can cost money or use up your plan. For a small first day, set `max_actions_per_day` to 3 in `config.json` first.

       python3 reactor.py run

4. The reactor keeps that terminal busy. To see your tray, open a second terminal in the same folder:

       python3 reactor.py tray

5. Say yes or no. One command can hold many numbers:

       python3 reactor.py approve 2 5 7
       python3 reactor.py approve 9 "keep it under 50 words"
       python3 reactor.py drop 8

Stop it any time with `python3 reactor.py stop`.

## The tray: tomorrow, prepared today

A parked item is not just a question. The reactor prepares it first: which page to open, what to click, who gets it, and the exact words that go out.
The finder also looks 24 hours ahead, so timed work is ready before it is due.

The tray starts with one list of every sign-in you need. Do those first, then say yes to the rest.
The worker must use the words you approved. If the real page is different, it stops and parks the item again.

## The two gauges

- **k** is how often the chain continues without you. At 0.90 you get about 10 actions per touch. At 0.99, about 100.
- **yield** is the share of action receipts marked done. Parked and failed tries count against it. High k with low yield is busywork. Fix the charter, not the loop.

## The three lights

Set these in `config.json`.

- **Go** (`allow`): starts as `read` and `write` (files in the work folder).
- **Park**: everything that is in neither list. Starts as `send` and `post`. It waits for your yes.
- **Never** (`never`): starts as `pay`, `delete` and `login`. You do these yourself.

**The lights are a plan, not a lock.** The agent labels its own actions, and it can label one wrong.
The real lock is the tools you hand it. By default, Claude Code gets file and search tools only (`--tools` and `--strict-mcp-config`), so it cannot run commands or use your connected apps. `--allowedTools` alone does not do this. Your own `CLAUDE.md` and hooks still load, from the work folder and `~/.claude`, and a hook can run commands. Did you install an earlier version? Stop the reactor, run `git pull`, run `python3 reactor.py models` once to fix your config, and start it again.
Codex, if you have it, can run commands, but only inside its own sandbox for the work folder.
Codex can also use the apps that you connected to it, such as your mail. The default switches take away the tools that send, post or delete, but it can still read your mail and write drafts.
Add a tool only when you are ready for the agent to use it.

## Limits that ship on

50 actions a day, spread out: at most 12 an hour, plus a burst of up to 3. 3 jobs at the same time. 30 minutes per model call. 2 tries per action. It shuts down after 4 failures in a row.

**Money:** each Claude Code call has a budget of $3 to do the work, and $2 to find, prepare or check it. A call can end slightly over its budget. If you pay by API, work plus check can reach $5 per action with Claude Code alone, so 50 actions could reach $250 a day. On a subscription, it uses your plan limits instead. Finding and preparing come on top. The kit sets no dollar limit for Codex or Hermes.

A message or post never retries by itself, because the first try may already be out.

## The model ladder

Each job has its own list of models in `config.json`, from cheapest to strongest:

- **find** picks the next move.
- **prep** gets waiting items ready.
- **do** does the work.
- **check** grades it.

`init` fills these lists from what your computer already has: Ollama, Claude Code, Codex and Hermes.
Hermes joins by itself only if it is the only agent, because it can carry many tools. You can add it by hand.
The loop starts on the cheapest model. If the answer is unusable or fails the check, it climbs to the next one.
After three tries, a model that is right less than 60% of the time loses that job for a week. `python3 reactor.py status` shows the scores.

A local model is a route like this:

    {"name": "local", "ollama": "qwen3.5:9b"}

Local models here can only return text. They have no tools, so they cannot open your files, send, buy or delete. By default they only get the find job. On the first live run, a 7B model found usable ideas in 17 seconds, then invented a patch for a file that it could not see. So the prep job starts with a model that can read.
That also makes this a safe place for an uncensored model. Do not move one into `do`: an agent that never says no also says yes to a scam it reads.

**When a model signs out or hits its limit,** the loop says so, gives you the sign-in command, and uses the next model on the list. It tries the first one again every 5 minutes. If every model is offline, it waits and then continues by itself.
**Before you leave it alone for a night,** run `python3 reactor.py doctor`. It asks every model one tiny question, and it warns you when a job has no backup model.
Did you install a new agent after `init`? Run `python3 reactor.py models` to add it. Exception: if Claude Code or Codex is installed, this skips Hermes. Add the `hermes` line below to `config.json` by hand.

Any other command works too, if it reads the prompt from stdin:

    {"name": "codex", "cmd": ["codex", "exec", "--skip-git-repo-check", "--sandbox", "workspace-write", "-c", "apps._default.destructive_enabled=false", "-c", "apps._default.open_world_enabled=false", "-"]}
    {"name": "hermes", "cmd": ["hermes", "chat", "--query-file", "-", "--oneshot", "--toolsets", "file,search"]}

## Keep it on

    python3 reactor.py service

This writes a service file for launchd (macOS) or systemd (Omarchy, Ubuntu, Mint) and prints the one command that starts it.
Watch it work with `python3 reactor.py watch`. Add ssh names to see your other computers in the same window: `python3 reactor.py watch mini hp`.
Any old laptop works, because the model runs elsewhere. Turn sleep off.

## Safety

- Run it on accounts and computers that you own.
- Do not put passwords or keys in the charter or the work folder.
- Private data, untrusted web pages and a way to send things out: give one agent two of these, never all three.

## Files

`CHARTER.md` is your goal and rules. `config.json` holds the limits. `state/receipts.jsonl` is the full history. `work/` is where the agent works.

## Status

Version 0.2. Early. If it breaks with yours, open an issue and paste the last lines of the output.

## More from me

[newiger.xyz](https://newiger.xyz) is where I write and show everything I build.
[Agent Screen](https://github.com/destrynewiger/agent-screen) shows every computer in your agent fleet on one page.
[OpenAgenticOS](https://github.com/destrynewiger/OpenAgenticOS) is a local dashboard for the agent tools on your machine.
[Goldfish](https://github.com/destrynewiger/goldfish) remembers which project you were in, on every computer.

MIT license.
