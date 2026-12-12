---
layout: post
title: "The first live run of my build loop crashed in two seconds"
description: "On December 5 at 03:32 I marked the loop's first real card Ready and the job died two seconds into the build. The cause was a model key saved with its variable name stuck on the front. Fifteen minutes later the first PR opened and a merge webhook closed the card."
date: 2026-12-12
tags: [dev-diary, ai-agents, docker, github-webhooks, debugging]
image: "images/loop-first-live-run-header.jpg"
---

*Dev diary, entry 2: building the loop. Entry 1 is [The 5-minute ghost in my build loop](/the-5-minute-ghost-in-my-build-loop).*

The loop is the self-hosted engineering platform I'm building under BoostPanda. It's a Docker stack, and the web UI, the CLI and MCP all call one API. A card goes in, a planner model writes a plan, a writer agent builds it, a reviewer checks it, and a PR opens. Entry 1 was about builds dying at exactly five minutes. This entry goes back six days, to the first time the whole thing ran against a real GitHub repo.

---

## Getting to a live run

On December 2 I reset the project to a self-contained, API-first Docker proof of concept. The weekend build started on December 3 with a set of my agents doing the work. By the evening of December 4 the priority was one card on a scratch repo going all the way to a real PR.

The card was small on purpose. It asked for a file with one line in it:

```text
slice:  Create acceptance-marker.txt containing exactly loop scratch acceptance
        followed by a newline. Change no other file. Commit the change.
finish: test "$(cat acceptance-marker.txt)" = "loop scratch acceptance"
```

The `slice` is the task and the `finish` is a shell command that has to pass. I threw that pair out in the December 11 reset and will write about it later. The writer was DeepSeek v4.1 flash and the reviewer was GPT-6.2-Astra, which Claude Opus 5.5 has since replaced.

GitHub can't reach my Mac, so to learn about the merge the setup opened a public webhook address. It forwards only GitHub's webhook path and requires the webhook secret. GitHub's test ping got through before I marked the card Ready.

## Two seconds, three retries

I marked the card Ready at about 03:32. The job started, crashed about two seconds into the build step, retried three times by itself and then stopped. The card landed in "needs attention". No money was spent and nothing reached GitHub.

The sandbox had copied the scratch repo, started the coding agent and could reach OpenRouter. The agent quit without writing anything, and the system marked the job "crashed" without saving the error. That missing message cost most of the next fifteen minutes. A long run of approval cards for log checks landed on my Mac, and I typed that I was confused about what was going on.

The agent working with me found the cause by running the coding agent the same way the system does. The model key in my `.env` had its own variable name stuck on the front of the value, so OpenRouter rejected it. The prefix came from when the key was first saved, and it was copied to my Mac unchanged. The agent removed it and checked that the model answered. I restarted the runner and retried the card through the API.

![Timeline of the first live run: card Ready at 03:32, crash seen at 03:34, key fixed and retry at 03:49, PR opened at 03:51, merged and card done at 03:53]({{ "/images/loop-first-live-run-timeline.png" | relative_url }})
*Fifteen minutes went to finding a prefix on a key. Source: timestamps of the setup chat for the run, converted to Istanbul time.*

## The first PR

About two minutes after the retry the PR was open. DeepSeek wrote the change, GPT-6.2-Astra approved it, and the commit that was written, tested and approved was the same commit. I marked the PR ready for review and merged it. GitHub sent the merge webhook to my Mac, the card moved to done and the job's workspace was cleaned up, at about 03:53.

Spend showed $0 for the run because spend tracking didn't exist yet. Entry 1 has a later version of the same problem.

## Two questions at 3am

While waiting I asked why we hadn't built this in Rust. The answer was that nearly all of a run's time goes to waiting on model calls, Docker, git, GitHub and Postgres, so Rust wouldn't change what I'd feel.

After the run I asked why I had to paste a token into the UI at all, since I hadn't designed it that way. Nobody had built a sign-in screen, so the agents added a box for the operator token as a stopgap. I decided the UI wasn't the focus yet, and I was glad the problem was visible.

## What changed the same day

Crashes now show the real reason in `loop watch`, with keys blanked out. A bad key is caught at startup. Setup is one command, `scripts/setup-local`, and it refuses a key pasted with its variable name on the front. CI got a full-pipeline test that runs the whole card flow against a fake OpenRouter and a fake GitHub in under 3 minutes. It went red when the bad key prefix was planted on purpose, the same check I wrote about in [Plant a bug before the reviewer sees the diff](/plant-a-bug-before-the-review).

Before the run I'd said I didn't want a budget cutting agents off mid-work, since a long loop might need to ask questions first. I set the card ceiling to $1000 so it never trips. The code now treats budgets as warnings, and the only hard stop is a provider refusal such as a 402. That stops the card as `budget_exceeded` and sends it to "needs attention" with no retries.
