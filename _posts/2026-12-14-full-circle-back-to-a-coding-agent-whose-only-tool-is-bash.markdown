---
layout: post
title: "Full circle back to a coding agent whose only tool is bash"
description: "pi, which I use every day, shows ads now, so I've come full circle back to a tool that just needs bash. bashcrab is my Rust port of mini-swe-agent v2.4.6, and the terminal UI is the part I changed."
date: 2026-12-14
tags: [ai-agents, rust, bashcrab, mini-swe-agent, open-source]
image: "images/bashcrab-header.jpg"
---

pi, which I use every day, shows ads now, so I've come "full circle" back to a tool that just needs bash. The meme I shared about it is the IQ bell curve:

![IQ bell curve meme. Left: "My harness just needs bash". Middle, crying: "No, it needs memory, skills, my aunt's pancake recipe and a sponsored completion". Right: "My harness just needs bash"]({{ "/images/bashcrab-meme.jpg" | relative_url }})

The tool I came back to is [bashcrab](https://github.com/aliirz/bashcrab), my Rust port of [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) v2.4.6. It's MIT licensed. I kept mini's behaviour and changed the terminal UI.

---

## One tool, run as a fresh subprocess

The model gets one tool, bash. By default it asks for commands through tool calls, and the text-based model classes read fenced commands from the reply instead. The README describes the rest of the step in one line: each command runs in an independent subprocess, and its output goes back into the conversation.

On the local machine, `src/env/local.rs` runs each command as `/bin/sh -c`, with stderr merged into stdout, so stdout and stderr come back interleaved the way mini returns them. Each command starts in its own process group. When the timeout runs out, which is 30 seconds by default, bashcrab kills the whole group, so background children go away with it. Because every command gets a new shell, a `cd` in one command doesn't carry over to the next.

The model ends a task by running `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT`. If a command's output starts with that line and exits with 0, the run stops as `Submitted`. Runs are saved as JSON with `trajectory_format: "mini-swe-agent-1.1"`, so mini's inspector can open them.

## What stayed the same as mini

bashcrab keeps mini's modes, slash commands, config layout and exit codes. Confirm asks before each command, yolo runs without asking, and in human mode you type the bash yourself while the model waits. At an approval prompt, `/y`, `/c` and `/u` switch to yolo, confirm and human mode, and `/h` prints help.

The config is mini's YAML with the same `agent`, `model` and `environment` sections, and `mini.yaml` is loaded by default. These are the settings from the end of its `agent` section:

{% raw %}
~~~yaml
  step_limit: 0
  cost_limit: 3.
  mode: confirm
~~~
{% endraw %}

`step_limit: 0` means no step limit, and `cost_limit: 3.` stops the run at $3. Mini uses Python's litellm to call models, and bashcrab uses the Rust crate liter-llm 3.0.4 for the same model class.

In side-by-side runs, the trajectories bashcrab saved matched mini's.

## The terminal UI

The terminal UI is the only part that's my own. The default output is plain terminal scrollback. `--tui` opens the Ledger, a ratatui view built around approval cards, when stdin and stdout are both terminals.

Before a command runs, `assess_risk` in `src/agent/risk.rs` checks its text against a fixed set of patterns, with no model call. It labels what it finds as "writes files", "deletes", "network", "sudo", "git push" or "git force". Plain output prints the labels under the command as a `risk:` line. The Ledger card shows the same line, and a destructive command gets a red border. For the `rm` check, the function blanks out quoted text first, so `echo "... rm b.txt"` isn't labelled as a delete.

Deletes, sudo and force operations also turn on a typed-`y` check. For those commands, pressing Enter on an empty prompt doesn't run anything. You have to type `y` and then Enter. In plain confirm mode, a bare Enter on a destructive command rejects it with the note "destructive command not confirmed". Human mode skips this check, and so does yolo in plain output, which is the mode batch and CI runs use. The docs site says the risk line "cannot tell whether every command is safe", which is fair, because a pattern match on the command text can miss things.

After a command in a local Git worktree, bashcrab shows a unified diff of small text files. The diff compares the files just before and just after that command, so edits you made earlier don't show up as new changes. Long output is cut to its first and last five lines, with a path to the full output. My own agents are working on the terminal output right now, on readability, diffs and the cost display.

## Why one tool fits how I review code

Last month I wrote about [Lauren Tan's pstack](https://aliirz.com/the-factory-comes-after-the-loop). My view since then is that I want to build a garden, not a factory. I still review the code, and I try to read less of it by having agents produce proof of what they ran. A coding agent with one tool fits that. Every action is a bash command in the transcript, so there's one place to check what the agent did. The risk labels and the typed `y` make the commands that delete files or push with force stand out before they run.

The code is at [github.com/aliirz/bashcrab](https://github.com/aliirz/bashcrab).
