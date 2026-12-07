---
layout: post
title: "ESLint is staying in JavaScript, so I timed the JavaScript fixes"
description: "Nicholas Zakas says ESLint won't be rewritten in Rust and that the JavaScript still has room to get faster. I linted ESLint's own 744 files with every release since September, two of the new performance PRs and oxlint. ESLint got about 8% faster. oxlint is still 8 times faster on one thread."
date: 2026-12-07
tags: [javascript, eslint, performance, rust, experiment]
image: "images/eslint-js-speed-header.jpg"
---

On December 3 Nicholas Zakas opened a GitHub discussion called [Why not rewrite ESLint in Rust?](https://github.com/eslint/eslint/discussions/21626) and answered it himself. ESLint has no full-time maintainers, and the most active people put in maybe 10 hours a week. The contributors are JavaScript developers, and the plugin world is npm packages. He also made a technical claim: V8 is fast, and ESLint's time goes to JavaScript performance footguns such as deoptimizations, garbage collection and slow paths like `for-of` loops in hot code. The [Hacker News thread](https://news.ycombinator.com/item?id=50773224) had 267 points this morning.

I care less about the language fight than about the claim, because it is checkable. The ESLint repo has a run of `perf:` commits since September, and the recent ones say at the top "This pull request was created with AI (Claude Fable 5.2)". Each one comes with its own measurements, taken on Windows 11 with Node 22.19. I build on Linux, so I ran them again on my box.

---

## The setup

The corpus is ESLint's own code: `lib/` and `tests/lib/` copied out of `main` at commit `2426fdb`. That is 744 JavaScript files, 427,897 lines and about 10.2 million bytes. ESLint linting itself felt right for a post about dogfooding.

The config turns on 187 core rules as errors. Those are the non-deprecated core rules (199 in total) that oxlint also implements, so both tools get the same rule names. Every ESLint run used `--concurrency=off` unless I say otherwise, wrote JSON to a file, and ran on Node 24.22.1 with 8 cores. I ran all configurations interleaved in random order for 7 rounds and took the median. The pairs I cared most about got a second batch of 15 rounds.

My box is shared with other jobs, and one run took 114 seconds because something else woke up. Medians absorb that, but a 2% difference on this box is noise, and I'll say so where it matters.

## Releases since September

![Horizontal bars of median lint time: ESLint 10.10.0 7.88 s, 10.11.0 7.59 s, 10.13.0 7.29 s, 10.16.0 7.24 s, main 7.25 s, main with concurrency auto 3.36 s, oxlint one thread 0.86 s, oxlint eight threads 0.58 s]({{ "/images/eslint-js-speed-timings.svg" | relative_url }})
*Same files, same 187 rules. The gray bars are published npm releases.*

ESLint 10.10.0 (September 4) took 7.88 seconds. Current `main` took 7.25 seconds, 8.0% less. The 15-round batch agreed: 7.80 seconds against 7.18, or 7.9%. The drop came in two steps of about 0.3 seconds each. 10.11.0 shipped [#21210](https://github.com/eslint/eslint/pull/21210), "Implement fast paths in critical areas", which among other things made `ajv` load lazily, because it pulls in about 40 modules that only matter once a rule schema needs validating. 10.12.0 and 10.13.0 added two changes from James Ross: normalized globals cached per `languageOptions` object, and a `no-redeclare` shortcut for variables with one declaration. I didn't install 10.12.0, so I can't split those two.

Eight percent in three months, with no change in language, is real. It is also nowhere near the gap with oxlint.

## The token store change

The most concrete of the new PRs is [#21555](https://github.com/eslint/eslint/pull/21555), merged on December 3 as [`cff5495`](https://github.com/eslint/eslint/commit/cff5495fe9b9086ade5b2bf75562cd473a8734df). `SourceCode` extends `TokenStore`, so every file builds a map from source offsets to token indices. That map used to be `Object.create(null)` with integer keys, which V8 stores as a hash table. Now it is an `Int32Array` as long as the source text:

```js
const isDense =
	size <=
	(tokens.length + comments.length) * MAX_DENSE_LOCATIONS_PER_ENTRY;
const map = isDense ? new Int32Array(size) : new Map();
```

`MAX_DENSE_LOCATIONS_PER_ENTRY` is 32. A file that is mostly one huge comment would make the typed array enormous, so above 32 characters per token it falls back to a `Map`. That fallback exists because a reviewer pointed out that a 32 MiB comment with one token allocated about 128 MiB for the index.

The PR claims building all the maps for its corpus went from 246 ms to 40 ms, and the memory they hold went from 94.5 MB to 38.6 MB. I wrote a trimmed standalone version of both shapes, parsed my 744 files with ESLint's own `espree`, and built each map type in a separate process:

```js
// node --expose-gc indexmap.js object    (or Int32Array)
function objectMap({ tokens, comments }) {
  const map = Object.create(null);
  for (let i = 0; i < tokens.length; i++) {
    map[tokens[i].range[0]] = i; map[tokens[i].range[1] - 1] = i;
  }
  for (const c of comments) { map[c.range[0]] = 0; map[c.range[1] - 1] = 0; }
  return map;
}

function typedMap({ tokens, comments }) {
  const size = Math.max(tokens.at(-1)?.range[1] ?? 0, comments.at(-1)?.range[1] ?? 0);
  const map = new Int32Array(size);
  for (let i = 0; i < tokens.length; i++) {
    map[tokens[i].range[0]] = i + 1; map[tokens[i].range[1] - 1] = i + 1;
  }
  for (const c of comments) { map[c.range[0]] = 1; map[c.range[1] - 1] = 1; }
  return map;
}
```

The comment entries are simplified (ESLint maps a comment to the next token), but the number of entries and their positions are the same. Memory is `heapUsed` plus `arrayBuffers` after two `gc()` calls, with all 744 maps kept alive.

![Bars comparing retained memory: plain object 96.7 MB in my run and 94.5 MB in the PR, Int32Array 38.9 MB in my run and 38.6 MB in the PR]({{ "/images/eslint-js-speed-index-map.svg" | relative_url }})
*Different OS, different Node major, 16 fewer files, and the memory numbers land within 2.2 MB of the PR.*

| | PR #21555 (Windows, Node 22.19) | My run (Linux, Node 24.22.1) |
| --- | --- | --- |
| Build all index maps, plain object | 246 ms | 257 to 320 ms |
| Build all index maps, `Int32Array` | 40 ms | 83 to 84 ms |
| Memory held, plain object | 94.5 MB | 96.7 MB |
| Memory held, `Int32Array` | 38.6 MB | 38.9 MB |
| Full CLI run, all core rules | 9,007 to 8,793 ms (-2.4%) | -1.8% in one batch, +0.7% in the other |
| Peak RSS of the CLI run | not reported | 921 to 859 MB, 934 to 908 MB |

The memory claim holds up almost exactly. The wall-clock claim is inside my noise, which the PR says about itself too: "the CLI difference is close to the noise in this batch". The description also carries a bold note that the real gain is the nearly 60% memory cut. That matches what I see. Peak RSS of the whole CLI run fell by 62 MB in one batch and 26 MB in the other, which matters more than 2% of wall time when CI runners are short on RAM.

## The traversal PR that is still open

His 9 to 10% figure links to [RFC #156](https://github.com/eslint/rfcs/pull/156), which proposes returning traversal steps as two parallel arrays instead of one object per step. The open PR [#21548](https://github.com/eslint/eslint/pull/21548) already implements that, plus an ancestry stack that uses push and pop instead of `unshift()` and `shift()`, compiled selector matching, and lazy creation of configured globals. Its own table says all core rules on the ESLint repo went from 8,478 ms to 7,845 ms, a 7.5% cut.

I checked out its head `19b15f5` and its base `ec52157` with the same `node_modules`. Both produced the same 84,448 messages in the same order. The head was 1.8% faster in the 7-round batch and 4.3% faster in the 15-round batch. Peak RSS dropped from 938 MB to 859 MB in the first batch and from 961 MB to 878 MB in the second. So it is faster on my box too, by less than the Windows numbers.

The part I liked most is in the PR description. Three changes the agent tried were taken out, and it says why. Storing listener rule IDs in the visitor ([#21558](https://github.com/eslint/eslint/pull/21558)) "made no measurable difference to a whole run". Caching merged rule options ([#21560](https://github.com/eslint/eslint/pull/21560)) "saved about 1 ms per run". A `RuleContext` class ([#21557](https://github.com/eslint/eslint/pull/21557)) broke `eslint-plugin-unicorn`, which wraps the rule context in a `Proxy`. The plugin tests for packages like `@eslint/json` and `eslint-plugin-unicorn` caught an earlier break in #21210 as well, where lazy getters in `lib/api.js` hid named exports from `cjs-module-lexer`.

For me that is the useful lesson about agent-written performance work. Generating ten speedups is cheap now. The work is measuring each one against a whole run and closing the ones that only win in a microbenchmark, and ESLint is doing that in public.

## Where the time goes per file

For each file, ESLint runs these steps in order, and the recent PRs touch most of them:

1. `FlatConfigArray#getConfig` ([#21568](https://github.com/eslint/eslint/pull/21568), merged Dec 6)
2. `espree` parse
3. `SourceCode` / `TokenStore` index map (#21555)
4. `eslint-scope` analysis, with lazy globals (#21548)
5. `SourceCode#traverse()` steps as parallel arrays (#21548, RFC 156)
6. Selector matching with compiled matchers (#21548)
7. Rule listeners

Every step before the rule listeners is overhead the linter pays for every file whatever rules you turn on. All of the recent PRs go after those steps. [#21568](https://github.com/eslint/eslint/pull/21568), merged on December 6, fixes `getConfig` being quadratic in the number of matched config objects. My corpus has one config object, so it can't show up in my numbers. A real `eslint.config.js` that spreads six shared configs would see it.

## The slow path he mentions

The `for` versus `for-of` point is easy to check. Here is the loop body over a million small objects, the shape of a token array:

```js
function indexed(arr) {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) sum += arr[i].end - arr[i].start;
  return sum;
}

function forOf(arr) {
  let sum = 0;
  for (const t of arr) sum += t.end - t.start;
  return sum;
}
```

After 20 warm-up calls, on Node 24.22.1, the indexed loop took a median of 2.12 ms per million elements and `for-of` took 7.31 to 7.35 ms. Destructuring `arr.entries()` took 8.93 to 9.01 ms. This is a microbenchmark and V8 can do better or worse inside a real function. Still, a 3.5 times gap on a loop that runs once per token is worth a look in any linter's hot path.

## oxlint on the same files

oxlint 1.96.0 with the same 187 rules took 0.86 seconds on one thread and 0.58 seconds on all 8. That is 8.4 times faster than ESLint `main` on one thread. With `--concurrency=auto`, ESLint gets to 3.36 seconds, still 5.8 times slower than oxlint on 8 threads, and its peak RSS goes from 859 MB to 1,613 MB.

The two tools do not report the same things under the same rule names. ESLint found 84,448 problems and oxlint found 67,723. Most of the gap is `sort-keys`: ESLint reports each key that is out of order (50,772), while oxlint reports one diagnostic per object with a suggested reordering (32,617). oxlint also linted four `.d.ts` and `.mts` files that my `files: ["**/*.js"]` pattern kept away from ESLint. Of the 57 rules that fired at all, 20 gave identical counts. If you switch tools, rerun your baseline and expect your suppression comments to need a pass.

## One flag and one environment variable

`--concurrency` has been in ESLint since 9.34.0 and still [defaults to `off`](https://eslint.org/docs/latest/use/command-line-interface). On this corpus `--concurrency=auto` cut the run from 7.25 to 3.36 seconds. That is the biggest speedup in this post, and it needs no code change, only more RAM.

The other thing I found was in my own shell. `bin/eslint.js` calls `module.enableCompileCache()` so V8 can reuse compiled code between runs, and my first startup numbers were identical with and without it. That happened because the box exports `NODE_DISABLE_COMPILE_CACHE=1`, which overrides the call. This shows you which state you are in:

```bash
node -p 'require("node:module").enableCompileCache()'
# { status: 3, message: 'Disabled by NODE_DISABLE_COMPILE_CACHE' }
```

With the variable removed, linting a single file took a median of 262 ms with the cache and 301 ms without it, over 21 runs each. 39 ms is nothing in CI. It adds up in a pre-commit hook that starts ESLint for each staged file. All the big runs above had the cache off, which adds the same constant to every ESLint row and does not change the comparisons.

I'll rerun this corpus when #21548 lands, to see whether its 1.8 to 4.3% on my box holds up in a release build.

*All numbers come from my runs on December 7, 2026, against ESLint `main` at `2426fdb`, ESLint 10.10.0 to 10.16.0 from npm, and oxlint 1.96.0.*
