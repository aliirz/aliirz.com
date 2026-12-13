---
layout: post
title: "The repo bundle that was too big for my build loop"
description: "On December 11 the first real client task I gave the loop crashed before the writer started, because the client's repo bundle was over a hardcoded 50 MiB limit. The fix packs only the tip of the default branch into the bundle, reads the limit from config with a 200 MiB default, and stops retrying a bundle that is too big."
date: 2026-12-13
tags: [dev-diary, ai-agents, git, docker]
image: "images/loop-repo-bundles-header.jpg"
---

*Dev diary, entry 3: building the loop. Earlier entries: [The 5-minute ghost in my build loop](/the-5-minute-ghost-in-my-build-loop) and [The first live run of my build loop crashed in two seconds](/the-first-live-run-of-my-build-loop).*

On the evening of December 11, I gave the loop its first real client task, a GitHub issue on a client's monorepo. The job crashed in the building station with `Repository bundle is over the size limit`, before the writer started. It retried three times by itself and stopped in "needs attention". Earlier that day the same client task had been blocked by an empty reviewer setting, and [entry 1](/the-5-minute-ghost-in-my-build-loop) covers what happened to it after the bundle was fixed.

---

## How the repo gets into the job

The job container never gets a GitHub token. Instead, the publisher, which runs inside the API service, fetches the repo from GitHub with the token and packs it into a git bundle. A bundle is one file that holds git objects and refs, and git can fetch from it like from a remote. The bundle goes into MinIO, and the runner passes it to the job container.

Before the fix, the publisher fetched the full history of `main` and bundled that ref:

```text
git fetch --quiet --no-tags <repo> refs/heads/main:refs/heads/main
git bundle create input.bundle refs/heads/main
```

That fetch took the whole history, and it always asked for a branch named `main`.

The size check was a constant, `MAX_BUNDLE_BYTES = 50 * 1024 * 1024`, which is 50 MiB, and a copy of it sat in three files. A bundle over that size failed with the error above. The loop counted that failure as an infrastructure crash, so it retried three times, although the bundle was the same size on every try. The incident notes don't record how far over 50 MiB the client's bundle was.

## Packing only the tip of the default branch

The hotfix changed what goes into the input bundle. The publisher now asks the remote which branch `HEAD` points at with `git ls-remote --symref`, fetches only that branch at depth 1 with no tags, and stores it under the local name `refs/heads/main`, because that is the ref the writer fetches from the bundle. The bundle holds the current tree of the default branch.

A depth-1 fetch leaves the tip commit without its parents, so the bundle is shallow. The writer starts from an empty repo inside the container, so the runner now writes the base commit into `.git/shallow` before the fetch:

```sh
git init /workspace; cd /workspace
printf '%s\n' "$1" > .git/shallow   # $1 is base_sha
git fetch /bundle/in.bundle refs/heads/main
```

The writer commits on top of that base, and the result bundle carries only the new commits.

The publisher pushes those commits at the end. It fetches the full default branch again, without the depth limit, and checks that the base commit is an ancestor of it before it pushes. Because the result bundle only needs the new commits, the full history stays on the publisher's side and never goes into the job.

![Before and after the bundle fix: the old input bundle held the full history of main and was checked against a hardcoded 50 MiB limit; the new one holds a depth-1 fetch of the default branch tip, checked against a configurable limit of 200 MiB by default and 512 MiB at most]({{ "/images/loop-repo-bundles.png" | relative_url }})
*What goes into the input bundle, before and after the fix. Source: the bundle hotfix merged on December 11.*

## A limit you can change, and no retries

The limit moved into one place, read once when the process starts. If the setting is empty, the limit is 200 MiB. A value that isn't a whole number from 1 byte to 512 MiB stops the process from starting. The API and the runner use the same limit.

An oversized bundle also got its own failure class, `bundle_limit`, with no automatic retries. The card goes to "needs attention", and the stored reason gives both numbers, in the form `Repository bundle is <size> bytes, over the <limit> byte limit`.

## What the shallow bundle changed for the reviewer

The hotfix was merged at 22:15 Istanbul time on December 11 and deployed, and the client task was started again. It got past the bundle, then ran into the five-minute timeout from entry 1.

The shallow history caused one more problem, found when the client task ran all the way through early on December 12. The reviewer's checkout came from the shallow writer workspace, so the reviewer couldn't run `git diff` between the base and the head. It judged the files at the head commit and allowed the change. A follow-up fix writes the diff from the writer workspace into the review checkout as a file the reviewer can read. If the base commit or that diff is missing, the review now fails with `review_diff_unavailable` instead of allowing the change.
