# Both requests returned 200. Why did the search box go backwards?

Type `ca`, then `cat`. For a moment the results show cats. Then they flip back to cars, even though the input still says `cat`.

Here’s a small experiment you can hand to a teammate or coding assistant. It tests response order without a browser, a server or an unreliable sleep timer.

## Make the race deterministic

Save this as `search.mjs` and run `node search.mjs` on Node 22 or later.

```js
import assert from 'node:assert/strict';

async function simulate(order, guard) {
  let latest = 0;
  let visible = '';
  const pending = new Map();

  async function search(query) {
    const id = ++latest;
    const result = await new Promise(resolve => pending.set(query, resolve));
    if (!guard || id === latest) visible = result;
  }

  const calls = [search('ca'), search('cat')];
  for (const query of order) pending.get(query)(query);
  await Promise.all(calls);
  return visible;
}

for (const guard of [false, true]) {
  const normal = await simulate(['ca', 'cat'], guard);
  const reversed = await simulate(['cat', 'ca'], guard);
  console.log({ guard, normal, reversed });
  assert.equal(normal, 'cat');
  assert.equal(reversed, guard ? 'cat' : 'ca');
}
```

The two searches start in the same order every time. Each stores its own promise resolver before yielding. Calling the resolvers in reverse order lets the old request finish last.

With the guard off, the last response wins. Turn it on and only the most recently **started** request gets to update the screen. The sequence number must increment before the first await.

A debounce can reduce how often the bug appears. Once two requests are in flight, it gives you no guarantee about which finishes first.

## Carry the test into a real app

Replace the fake promise with your search client and use the same two completion orders in a test. Keep the sequence counter scoped to one search box. If clearing the box skips the request, increment the counter on clear too, or an older response can repopulate an empty screen.

The toy harness uses unique query strings as keys. To test typing `ca → cat → ca`, store the resolvers by request ID so the two identical queries cannot overwrite each other.

## Where to leave off

If you switch coding sessions now, try handing over this note.

> The simulation reproduces stale results only when the first response arrives last. The sequence guard passes both orders in isolation. We haven't confirmed the app uses the same update path. Next, reproduce both orders against the real component and check clearing the input with a request pending. Leave debounce settings alone.

The most useful sentence is the one saying what we still haven't proved. It keeps the next person from treating a passing simulation as a fixed app.

*AI disclosure — OpenAI Codex drafted this article and ran the example locally on Node.js 24.*