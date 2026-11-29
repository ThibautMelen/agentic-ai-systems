# 🛰️ Real-World Radars

**These are the actual files running the [nika](https://github.com/supernovae-st/nika) distribution campaign** (July 2026) — copied verbatim from the operator's daily rhythm, not demos (since migrated to the Nika 0.125 `.nika` grammar). Each one is checked by this repo's CI on every push.

| File | What it does every morning | Cost |
|---|---|---|
| [`reddit-keyword-radar.nika`](reddit-keyword-radar.nika) | Target-subreddit feeds → keyword filter → diff vs yesterday → only NEW threads | $0 · zero model |
| [`github-traffic-ledger.nika`](github-traffic-ledger.nika) | GitHub traffic + release downloads (human/CI split) across 4 repos → one NDJSON line/day | $0 · zero model |
| [`deps-release-radar.nika`](deps-release-radar.nika) | Release feeds of the real workspace deps → only the new ships | $0 · zero model |

## Why they're interesting as *patterns*

- **State-file diff** — read last run (`on_error: recover:` a literal on first run — never a sibling-task reference, that's a [race](https://github.com/supernovae-st/nika/issues/402)) → compare → write next state. You only ever see what's NEW.
- **Resilient fan-out** — `for_each` + `fail_fast: false` + per-item `recover:`: one rate-limited feed yields empty instead of killing the batch.
- **Type-guarded state** — a corrupted state file folds to `[]` instead of crashing the diff (`try fromjson catch []`, then an array-type check).
- **Receipts** — every run writes a hash-chained trace; `nika trace verify` exits 0 or names the first broken link.

**The resilience patterns, visible** — a task fails, `on_error` recovers it, the batch survives:

![A task fails mid-run; on_error recover kicks in and the workflow completes with the failure named in the verdict](https://raw.githubusercontent.com/supernovae-st/nika/main/media/gifs/on-error-recover.optimized.gif)

## Run them

```bash
brew install supernovae-st/tap/nika
nika check reddit-keyword-radar.nika   # static audit, offline
nika run  reddit-keyword-radar.nika    # zero keys needed
```

The traffic ledger needs `gh` authenticated against your own repos — swap the `repos:` const and it measures *your* campaign instead.
