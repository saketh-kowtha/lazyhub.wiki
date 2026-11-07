# Large Repositories and Performance

Understand paging, visible limits and the performance checks behind large-repository support.

D16 calls the product principle “fast and complete”: never silently truncate data.
Shipped work includes cursor paging for PRs, issues and review threads, bounded chunked diff loading and windowed rendering.
Windowing draws visible rows rather than every loaded row; caching can seed a view while it refreshes.

The PR list reports loaded counts such as N of M, loading-more status and end-of-list status.
When GitHub search caps results, its notice tells you to refine the search or filter to reach older PRs.
Fixed-size calls are inventoried in the paging audit test with a completeness reason.

The memory harness defaults to a 150 MB peak RSS budget; its recorded Linux/Node 22 baseline is 105 MB.
Those are test/pty/memory.js figures, not a guarantee for every machine.
The scale fixture covers 1,200 PRs and a 1,000-file diff.

```bash
LAZYHUB_PERF=1 lazyhub
lazyhub perf report
```

Performance data stays local.
**Planned:** D16's larger seeded fixtures, additional latency/call-count gates and prefetch work remain planned beyond the checks already shipped.

**See also:** [[Configuration]], [[Troubleshooting and FAQ]]

**Derived from:** [docs/ARCHITECT_DECISIONS.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/ARCHITECT_DECISIONS.md), [docs/ARCHITECTURE.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/ARCHITECTURE.md), [test/pty/memory.js](https://github.com/saketh-kowtha/lazyhub/blob/main/test/pty/memory.js), [docs/TEST_PLAN.md](https://github.com/saketh-kowtha/lazyhub/blob/main/docs/TEST_PLAN.md), [src/features/prs/list-view.jsx](https://github.com/saketh-kowtha/lazyhub/blob/main/src/features/prs/list-view.jsx), [src/paging-audit.test.js](https://github.com/saketh-kowtha/lazyhub/blob/main/src/paging-audit.test.js)
