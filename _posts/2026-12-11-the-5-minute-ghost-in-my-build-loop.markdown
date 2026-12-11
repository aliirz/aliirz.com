---
layout: post
title: "The 5-minute ghost in my build loop"
description: "Four builds in my loop died at 5 min 07 s with a bare \"fetch failed\". The egress proxy looked guilty, but Node's built-in fetch gives up after 300 seconds without response headers. A repro with a server that answers after 320 seconds fails the same way, and the fix is one option."
date: 2026-12-11
tags: [dev-diary, ai-agents, nodejs, undici, debugging]
image: "images/loop-five-minute-timeout-header.jpg"
---

*Dev diary, entry 1: building the loop.*

The loop is a self-hosted engineering platform I'm building under BoostPanda. It's a Docker stack that runs on any machine, and it's API-first: the web UI, the CLI and MCP all call the same API. One codebase serves my own org and client teams.

In the current v1 flow, I give it a prompt or a Linear ticket and pick a repo. A planner model (Sonnet 5.5) writes a plan, and I edit and approve it. Then a writer agent builds the change and a reviewer checks it against each goal in the plan, going back and forth until it passes. At the end the loop takes screenshots as evidence and opens the PR. The writer is DeepSeek v4.1 flash, running inside the pi coding agent in a sandboxed job container behind an egress proxy.

---

## Four failures at 5 min 07 s

On December 11, four build attempts in a row died at exactly 5 min 07 s. Each one ended with a bare `fetch failed` and nothing else. Everyone suspected the egress proxy that sits in front of the job containers.

The real cause was on the client side. Node's built-in `fetch` is implemented by undici, and undici waits at most 300 seconds for the response headers to arrive. The builds take 13 to 25 minutes, and the caller only gets headers once the build is done, so any build longer than five minutes hit that limit.

The other half of the bug was what happened after the caller gave up. The writers in the job containers kept running, and they finished the fix with passing tests. Nothing was listening for the result anymore. Those orphaned runs were also recorded as $0 in the cost ledger, even though they had spent real tokens.

## Reproducing the 300-second cutoff

The repro is a small Node server that sends its headers and body together after 320 seconds:

```js
// server.mjs (late headers)
http.createServer((req, res) => {
  setTimeout(() => {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ result: 'build finished' }));
  }, 320_000);
}).listen(18081, '127.0.0.1');
```

The client is Node's built-in `fetch` with no options, and the script prints `err.cause`, where undici puts the real error:

```js
const t0 = Date.now();
try {
  const res = await fetch('http://127.0.0.1:18081/build');
  console.log('OK', await res.text());
} catch (err) {
  const s = ((Date.now() - t0) / 1000).toFixed(1);
  console.log(`FAILED at ${s}s: ${err.message}; cause ${err.cause.code} (${err.cause.message})`);
}
```

On Node v24.22.3, which bundles undici 7.30.2, it printed:

```text
FAILED at 300.8s: fetch failed; cause UND_ERR_HEADERS_TIMEOUT (Headers Timeout Error)
```

The server logged that the client went away at 300.7 s, and it finished its work at 320.0 s anyway. That's the same pattern as the loop: the caller reports a failure while the job keeps going and completes.

The [undici docs](https://undici.nodejs.org/#/docs/api/Client) give `headersTimeout` a default of `300e3` milliseconds. The loop's attempts failed at 5 min 07 s, 6 seconds later than my repro. The incident notes don't say where those extra seconds went.

![Timeline of the build request: the loop caller fails at 5 min 07 s, the writer keeps going and finishes after 13 to 25 minutes, and in the repro default fetch fails at 300.8 s while the server answers at 320 s]({{ "/images/loop-five-minute-timeout.png" | relative_url }})
*The caller stops waiting at about five minutes, and the writer keeps working for another 8 to 20 minutes. Sources: the loop incident on Dec 11, and my repro on Node v24.22.3.*

## Fixes that worked in the repro

The direct fix is to raise or disable the two timeouts on an undici `Agent`. You can pass it per request with the `dispatcher` option, which only changes that one call:

```js
import { Agent } from 'undici';

const res = await fetch(url, {
  dispatcher: new Agent({ headersTimeout: 30 * 60e3, bodyTimeout: 30 * 60e3 }),
});
```

Or you can set it once for the whole process with `setGlobalDispatcher`. The [Node docs](https://nodejs.org/api/globals.html#custom-dispatcher) note that this changes the dispatcher for built-in `fetch` too, and it did in my test:

```js
import { Agent, setGlobalDispatcher } from 'undici';

setGlobalDispatcher(new Agent({ headersTimeout: 0, bodyTimeout: 0 })); // 0 disables
```

Both versions, and the per-request one with 30-minute limits, got the response at 320.0 s. `Agent` came from undici 7.30.5 on npm, since Node doesn't expose it as a built-in module.

The global version changes the timeouts for every `fetch` in that process, including calls to model APIs or GitHub. The per-request `dispatcher` keeps the change on the build call.

If you control the server, there's another route. undici also has a `bodyTimeout`, which measures the gap between body chunks and defaults to 300 seconds as well. A server that sends its headers right away and then stays quiet until the build ends runs into that one instead. In my repro, a server that sent headers immediately and the body at 320 s made the default `fetch` fail like this:

```text
headers received at 0.0s, status 200
FAILED at 300.7s: terminated; cause UND_ERR_BODY_TIMEOUT (Body Timeout Error)
```

With the server writing a single space every 20 seconds after the early headers, the default `fetch` got the full body at 320.0 s. The client then has to ignore those keepalive bytes when it reads the result.

| Case | Client result |
| --- | --- |
| Headers at 320 s, default `fetch` | `fetch failed`, `UND_ERR_HEADERS_TIMEOUT`, at 300.8 s |
| Headers at 320 s, `dispatcher` with 30 min timeouts | OK at 320.0 s |
| Headers at 320 s, `setGlobalDispatcher` with 30 min timeouts | OK at 320.0 s |
| Headers at 320 s, `setGlobalDispatcher` with both timeouts 0 | OK at 320.0 s |
| Headers at once, body at 320 s, default `fetch` | `terminated`, `UND_ERR_BODY_TIMEOUT`, at 300.7 s |
| Headers at once, a space every 20 s, default `fetch` | OK at 320.0 s |

## What the timeout fix leaves open

The writers in those orphaned runs finished with passing tests, but the caller only saw `fetch failed`, and the cost ledger recorded $0 for runs that had spent real tokens. Raising the timeout gets the caller an answer again. It doesn't help a run whose caller goes away for some other reason, like a restart. Durable runs that survive restarts are on the list for after v1.

A hotfix for the timeout was in progress on December 11. This is the first entry in a diary about building the loop, and I'll write up the next piece as it happens.
