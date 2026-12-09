# Constructive's GraphQL server under multi-tenant HTTP load

Measured on 2026-12-08 with the multi-tenant HTTP benchmark from
[constructive#2126](https://github.com/constructive-io/constructive/pull/2126). It compares Constructive main, which runs
its own schema-scoped introspection on PostGraphile 5.1.4, with
[constructive#2113](https://github.com/constructive-io/constructive/pull/2113), which moves the server to PostGraphile
`5.3.0-aardvark.main-20261207134635` with multipass introspection. See the [5.3.0 report](README.md) for the memory repro.
A [second run](#three-stages-stock-scoped-and-multipass-introspection) adds main with PostGraphile's stock
introspection of the whole database, the server before scoped introspection.

## Summary

- **Cold handler builds:** a new tenant's handler built in 28–43 ms with multipass
  and 464–617 ms on main (medians per capacity level, 25 to 400 tenants).
- **Resident memory:** with 400 resident tenant handlers the server's RSS was 618 MiB with multipass and
  1,027 MiB on main. Each additional handler added about 0.9 MiB with multipass and 1.8 MiB on main
  between 25 and 400 handlers.
- **More tenants than the cache holds** (480 tenants, cache limit 400): handlers are evicted and rebuilt during steady
  traffic. With multipass the driver sent 953 of 960 scheduled requests and reached all
  480 tenants, with a p99 of 87 ms. On main it sent 791 and reached
  419 tenants, with a p99 of 2,870 ms: rebuilds took 732 ms against
  30 ms and filled the driver's 8 in-flight slots.
- **New tenants arriving under load** (impact workload): the first request to a cold tenant took 160 ms at the
  median (360 ms at p95) with multipass, against 2,765 ms (3,904 ms) on main.
  Hot-tenant p99 during cold batches was 50 ms against 130 ms. The hot-tenant median was lower on main
  (8.5 ms against 12.5 ms) in all three trials; this benchmark does not show why.
- **Three stages** ([below](#three-stages-stock-scoped-and-multipass-introspection), 5 to 20 resident tenants, cache limit
  20): with PostGraphile's stock introspection each handler added about 71 MiB of RSS, and 20 resident tenants
  took 1,743 MiB, against 259 MiB with scoped introspection and 221 MiB with multipass. New
  tenants' handlers built in 448–875 ms (stock), 432–664 ms (scoped) and 41–59 ms
  (multipass). With 24 tenants and room for 20, p99 was 5,476, 1,743 and 186 ms in the same order.

![Server RSS with resident tenant handlers](figures/cnc-http-rss.svg)

![Cold handler build time](figures/cnc-http-build.svg)

## Three stages: stock, scoped and multipass introspection

This run adds the server as it was before Constructive's scoped introspection. It is main with the scoped preset
switched off by a lab-only change (`LAB_STOCK_INTROSPECTION=1`, not pushed), so every handler uses PostGraphile
5.1.4's stock introspection of the whole database. Stock handlers are large, so the run loads 5, 10, 15 and 20
tenants with a cache limit of 20, then 24 tenants to force evictions. The fixture is a fresh copy of the same 480
tenants. The driver and the other server settings are those of the run above, except the cache: an entry limit of 20
and a 16 GiB heap budget, so that the entry limit applies. Three trials per build, alternating builds; medians.

| | Stock (5.1.4) | Scoped (5.1.4) | Multipass (5.3.0) |
| --- | ---: | ---: | ---: |
| RSS with 20 resident handlers | 1,743 MiB | 259 MiB | 221 MiB |
| RSS added per handler | 71 MiB | 1.8 MiB¹ | 0.9 MiB¹ |
| Cold handler build, median per level | 448–875 ms | 432–664 ms | 41–59 ms |
| Steady p99 with 20 resident handlers | 34.5 ms | 30.6 ms | 26.7 ms |
| 24 tenants, cache limit 20: requests sent of 960 | 270 | 933 | 935 |
| 24 tenants: handler rebuilds, median rebuild | 42, 1,868 ms | 160, 561 ms | 900, 29 ms |
| 24 tenants: p99 | 5,476 ms | 1,743 ms | 186 ms |
| Peak RSS of the run | 1,966 MiB | 589 MiB | 526 MiB |

¹ From the run above (25 to 400 handlers). Between 5 and 20 handlers, scoped and multipass RSS moved by up to
105 MiB with garbage collection, more than these handlers add.

![Server RSS with stock, scoped and multipass introspection](figures/cnc-http-stages-rss.svg)

![Cold handler build time with stock, scoped and multipass introspection](figures/cnc-http-stages-build.svg)

- **Memory.** Stock introspection keeps the whole database catalog in every handler: about 71 MiB of RSS per tenant
  on this fixture, against 1.8 MiB with scoped introspection and 0.9 MiB with multipass. The cost grows with
  the whole database, not with the tenant's own API (scenario A in the [5.3.0 report](README.md)).
- **Builds.** Stock builds took 448–875 ms. Once evictions began, its rebuilds took 1,868 ms, the driver's 8
  in-flight slots filled, and it sent 270 of 960 requests. Multipass rebuilt 900 handlers for 935 requests
  at 24 tenants and kept p99 at 186 ms.
- **Resident handlers serve alike.** With every tenant resident, steady p99 was 34.5, 30.6 and 26.7 ms. The
  introspection mode changes memory and build time, not the cost of serving a built handler.
- **Checks.** No trial had failed responses or HTTP 503s. The analyzer matched every client send to a server receipt.
  A two-second chart render ran on the host during the first stock trial's 15-tenant phase; that phase's RSS and
  p99 are in line with the other two stock trials.
- **CPU.** In a pilot, stock builds kept whole-host CPU above 85% for two consecutive seconds, which stops a trial,
  so the runner's CPU guard was off for all three builds in this run. CPU peaked at 100% in the stock trials,
  66% scoped and 61% multipass.
- **Skipped sends.** At 5 to 20 tenants the driver skipped 12–20% of scheduled sends in every build because it
  woke up late, as at the first level of the run above.
- **Cache estimate.** The cache sizes a stock handler at about 55 MiB, close to its real cost. It sizes scoped and
  multipass handlers at 10–13 MiB against their 1–2 MiB.

## Capacity workload

Tenant hosts are added in steps; after each step the driver sends 20 requests per second across all loaded hosts for
48 s, then checks one host. Every response is checked against that tenant's own data.

| Loaded tenants | Resident, main | Resident, multipass | RSS MiB, main | RSS MiB, multipass | Cold build ms, main | Cold build ms, multipass | Steady p99 ms, main | Steady p99 ms, multipass |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 25 | 25 | 25 | 333 | 296 | 464 | 43 | 33.9 | 35.3 |
| 100 | 100 | 100 | 503 | 360 | 493 | 29 | 37.6 | 36.3 |
| 200 | 200 | 200 | 706 | 437 | 524 | 28 | 33.1 | 31.5 |
| 300 | 300 | 300 | 906 | 527 | 574 | 28 | 44.5 | 32.7 |
| 400 | 400 | 400 | 1,027 | 618 | 617 | 28 | 123.0 | 37.4 |
| 480 | 400 | 400 | 1,469 | 1,382 | 560 | 31 | 2,870.0 | 86.9 |

At 480 tenants the cache limit (400) evicts handlers that steady traffic then rebuilds. In the 48 s phase the driver
scheduled 960 requests; it sent 791 on main (reaching 419 tenants, 87 rebuilds)
and 953 with multipass (reaching 480 tenants, 796 rebuilds), medians of three trials.
The driver skips a scheduled request when 8 are already in flight, and also when it wakes up late. Late wake-ups cost
13–15% of sends at 25 tenants, the first level, and 1–2% at 100 to 400 tenants, in both builds.
Every capacity request returned the tenant's own data; none failed or returned 503.

Peak RSS came while evicted handlers were being rebuilt, in the 480-tenant phase or the revisit that follows it: a
median of 1,469 MiB on main
(1,314–1,477 MiB) and 1,391 MiB with multipass (739–1,409 MiB). It depends on when
garbage collection runs. At the end of the 480-tenant phase the multipass server held 395, 1,144 and 1,155 MiB of heap in the three
trials, with 400 handlers resident each time; the difference is garbage from rebuilding evicted handlers that
had not been collected yet. Resident memory is therefore compared at 400 tenants, where no handler is evicted.

## Impact workload

40 hot tenants receive 20 requests per second throughout. The remaining 440 tenants arrive in batches of 40, at most 8
cold requests in flight; each batch phase lasts at least 20 s. Builds use the server defaults: 2 concurrent builds, a
queue of 64 and a 30 s queue wait.

| | main | multipass |
| --- | ---: | ---: |
| Hot p50 / p99 before cold batches, ms | 13.7 / 39.8 | 13.6 / 38.3 |
| Hot p50 / p99 during cold batches, ms | 8.5 / 129.5 | 12.5 / 49.8 |
| First request to a cold tenant, p50 / p95 ms | 2,765 / 3,904 | 160 / 360 |
| Cold requests answered 503 | 0 of 440 | 0 of 440 |

## Method

- **Server.** Each trial starts a fresh server process on loopback with `NODE_ENV=production`, `GRAPHILE_ENV=production`,
  `API_IS_PUBLIC=true`, `GRAPHILE_CACHE_MAX=400` and Node's `--max-old-space-size=3072`. The server connects as a
  NOBYPASSRLS login that is a member of the request roles only.
- **Cache heap budget.** The cache sizes each entry by the heap growth during its build, which also counts the build's
  garbage and concurrent builds. At 400 handlers that came to 13.0 MiB per handler on main and 12.4 MiB with multipass,
  while each handler added about 1.8 and 0.9 MiB of RSS. The default budget, half of V8's heap limit, is
  1,632 MiB with this heap size, so the cache would have started evicting at about 130 handlers in both builds. `GRAPHILE_CACHE_MAX_HEAP_BYTES` was raised to 6 GiB so that the entry limit applies.
  In one main trial the estimate still reached 6 GiB at 480 tenants, and the cache ended that phase with 390 handlers.
- **Code.** main is Constructive `6d4346444` plus the benchmark commits of #2126; multipass is #2126 (`4edd52643`) on #2113, the
  same benchmark commits on the same main. Server-side traces come from the same tracing code in both.
- **Fixture.** One PostgreSQL 18 database with Constructive's platform schemas and 480 tenants. Each tenant has its own
  database record, API, hostname, schema, one table and one function, and is reached through Host-based routing.
- **Trials.** Three trials per build and workload, alternating builds, medians reported. Latencies come from the client;
  build times, memory and handler counts from the server's trace. The database stayed warm across trials. In every
  trial the analyzer matched each client send to a server receipt and found no dropped trace events.
- **Host.** arm64 VM, 6 vCPU, 6.8 GiB RAM, Node 24.22.3. Server, PostgreSQL and the load driver shared the host; a trial
  aborts if whole-host CPU exceeds 85% in two consecutive one-second windows.

## Limits

- One machine: the driver, server and database share CPU, and the database is on loopback. Whole-host CPU in one-second
  windows peaked at 97% during the main trials and 64% during the multipass trials, so main's longer builds also
  competed with the driver and the database. Over a network, multipass's extra catalog round trips add latency to each
  build.
- The tenants are small (one table, one function), so these builds are faster and lighter than real tenant APIs.

[`constructive-http.json`](constructive-http.json) holds the per-level medians and the per-trial impact values.
