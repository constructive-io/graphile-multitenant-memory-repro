# PostGraphile 5.3.0 with multipass introspection

Measured on 2026-12-08. This compares PostGraphile 5.2.2, the current npm release, with
`5.3.0-aardvark.main-20261207134635` (npm `snapshot-main`, the 5.3.0 release candidate) running with
`gather.pgMultipassIntrospection: true`, in this repository's `bench:memory` matrix and in Constructive's GraphQL server.

With 50 tenant instances held in one process, 5.3.0 with multipass retained 140 MiB of JavaScript heap
where 5.2.2 retained 1,244 MiB (−89%). Peak RSS fell from
1,901 to 409 MiB (−79%), and the 50 schema builds took
3.2 s instead of 53.1 s.

| 50 tenant instances, 60-tenant database | 5.2.2 | 5.3.0 + multipass | Change |
| --- | ---: | ---: | ---: |
| Retained JS heap | 1,244 MiB | 140 MiB | −89% |
| Peak RSS of the process | 1,901 MiB | 409 MiB | −79% |
| Schema build time, all 50 | 53.1 s | 3.2 s | 16.5× faster |

## One tenant instance in a growing database

Scenario A builds one target instance while the database holds N other tenant schemas. With 5.2.2 the instance
introspects the whole database, so its retained heap grows with every other schema: 4.4 MiB at N = 1,
58.3 MiB at N = 150. With multipass it reads only what its own schemas reach and stays at 3.1 MiB.

![Retained heap of one tenant instance as unrelated schemas grow](figures/unrelated.svg)

| N | Heap, 5.2.2 | Heap, 5.3.0 + multipass | Peak RSS, 5.2.2 | Peak RSS, 5.3.0 + multipass | Build ms, 5.2.2 | Build ms, 5.3.0 + multipass |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 4.4 | 3.1 | 140 | 140 | 127 (110–237) | 103 (97–106) |
| 20 | 10.9 | 3.1 | 199 | 140 | 228 (173–231) | 91 (91–113) |
| 60 | 25.5 | 3.1 | 280 | 140 | 339 (310–355) | 114 (103–114) |
| 150 | 58.3 | 3.1 | 350 | 140 | 1,048 (723–2,157) | 141 (109–155) |

Heap and RSS in MiB. Build time is one schema build; the median comes first, then the range of the three runs.

## Many tenant instances

Scenario B keeps M instances of a 60-tenant database alive in one process. Each additional instance costs about
24.9 MiB of retained heap with 5.2.2 and 2.8 MiB with multipass.

![Retained JS heap with M tenant instances](figures/instances-heap.svg)

![Peak RSS with M tenant instances](figures/instances-rss.svg)

![Schema build time with M tenant instances](figures/instances-build.svg)

| M | Heap, 5.2.2 | Heap, 5.3.0 + multipass | Peak RSS, 5.2.2 | Peak RSS, 5.3.0 + multipass | Build ms, 5.2.2 | Build ms, 5.3.0 + multipass |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 25.7 | 3.6 | 218 | 141 | 371 (249–490) | 114 (94–120) |
| 10 | 252 | 30.5 | 598 | 250 | 5,349 (4,305–21,607) | 700 (690–753) |
| 50 | 1,244 | 140 | 1,901 | 409 | 53,107 (31,669–59,165) | 3,213 (2,764–3,477) |

Build time is the sum of the M schema builds, one at a time.

## In Constructive's GraphQL server

Constructive's server gives each tenant API its own cached PostGraphile handler, built with Constructive's full preset
and plugins. One handler was measured on Constructive's handler-heap regression fixture: the platform schemas, an example
app, and 100 unrelated schemas with 2,000 tables.

![Retained heap of one handler in Constructive's GraphQL server](figures/cnc-heap.svg)

![Handler build time in Constructive's GraphQL server](figures/cnc-build.svg)

| Handler | Retained heap, MiB | Build, ms |
| --- | ---: | ---: |
| 5.1.4, whole-database introspection | 121.73 (116.40–122.12) | 989 (900–1,353) |
| 5.1.4 + Constructive scoped introspection | 2.70 (2.43–2.91) | 657 (586–727) |
| 5.3.0 + multipass | 1.47 (1.24–1.68) | 99 (93–131) |

Medians of 12 rebuilds of the same handler across 3 fresh processes, with the range in
parentheses. The first build in each process also loads code and is excluded. The 5.1.4 handlers run Constructive main at
[`4999ce6`](https://github.com/constructive-io/constructive/commit/4999ce6d5), the base of
[constructive#2113](https://github.com/constructive-io/constructive/pull/2113), which moves the server to multipass. The
multipass handler runs that pull request with its PostGraphile pins moved to `5.3.0-aardvark.main-20261207134635`. The whole-database handler
is the 5.1.4 build with Constructive's scoped preset removed. Constructive's scoped introspection is its own port of the
schema-scoped idea, which multipass replaces upstream.

The [HTTP load report](constructive-http.md) measures the whole server with 480 tenant APIs on one database. With
400 resident handlers its RSS was 618 MiB with multipass against 1,027 MiB on Constructive main,
and a new tenant's handler built in 28–43 ms against 464–617 ms. Its [second run](constructive-http.md#three-stages-stock-scoped-and-multipass-introspection) adds stock
introspection: about 71 MiB of RSS per handler on the same database.

## Method

- **Matrix.** `bench:memory`: scenario A with N = 1, 20, 60, 150 and scenario B with M = 1, 10, 50. Each point ran in
  three fresh Node worker processes, one at a time, and the tables show medians. Stock Amber preset with the upstream
  `PgIntrospectionPlugin`. Apart from the package versions, the only difference between the two arms is
  `gather.pgMultipassIntrospection: true` on 5.3.0.
- **Retained JS heap.** `heapUsed` after the instances are built and each has answered the same Host-routed query,
  then 5.5 s idle and 3 forced GCs, minus the same worker's baseline.
- **Peak RSS.** The worker's lifetime maximum resident set (`process.resourceUsage().maxRSS`) for the whole process,
  including warm-up.
- **Build time.** Schema build of each instance, summed over M in scenario B.
- **Versions.** 5.2.2 arm: postgraphile 5.2.2, graphile-build-pg 5.2.2, graphile-build 5.2.1,
  grafast 1.2.2, @dataplan/pg 1.2.2, pg-introspection 1.0.2. 5.3.0 arm: postgraphile and
  graphile-build-pg 5.3.0-aardvark.main-20261207134635, with graphile-build, grafast, @dataplan/pg and pg-introspection from the same
  snapshot (`upstream-snapshot/package.json`). graphql 16.15.0, grafserv 1.0.4 and pg 8.23.1 in both.
- **Correctness.** `pnpm test:upstream` passed 86 of 86 on 5.3.0 with multipass on, including the multipass
  enum-function regression test. The target instance's printed SDL has the same hash on 5.2.2 and 5.3.0.
- **Host.** arm64 VM, 6 vCPU, 6.8 GiB RAM, Node v24.22.3, PostgreSQL 17.7 (Debian 17.7-3.pgdg12+1) from
  `compose.yaml` on loopback, `NODE_ENV=production` and `GRAPHILE_ENV=production`. Each benchmark ran alone in a
  memory-capped cgroup without swap. The server measurement used the same host with PostgreSQL 18.
- **Source.** The 5.3.0 arm was measured at `3e0784b`; later commits change only documentation and test formatting.
  The 5.2.2 arm ran the same source with `upstream-snapshot/` pinned to the release set above.

## Limits

- Synthetic tenants. The numbers describe this fixture, not every schema.
- The database ran on loopback, where multipass's extra catalog round trips cost almost nothing. Over a network,
  each pass adds latency to a build.
- Build times vary between runs on a shared VM (ranges above). Retained heap varied by less than 1% between runs.
- RSS includes allocator and native memory; peak RSS includes warm-up work that is later released.

## Reproduce

```sh
pnpm install --frozen-lockfile
pnpm upstream:install
pnpm build
pnpm db:up
BENCH_PROFILE=stock BENCH_MULTIPASS=1 NODE_ENV=production GRAPHILE_ENV=production \
  node --import ./dist/src/runtime/use-upstream-snapshot.js dist/src/cli/preflight.js mp-on
BENCH_PROFILE=stock BENCH_MULTIPASS=1 BENCH_RUN=mp-on NODE_ENV=production GRAPHILE_ENV=production \
  node --import ./dist/src/runtime/use-upstream-snapshot.js dist/src/cli/bench.js memory
```

For the 5.2.2 arm, pin `upstream-snapshot/package.json` to the release set listed under Method, replace the snapshot
entries in `upstream-snapshot/pnpm-workspace.yaml` (drop the `overrides`), delete `upstream-snapshot/pnpm-lock.yaml`,
run `pnpm --dir upstream-snapshot install` and `pnpm build`, then run the same `bench.js memory` command with
`BENCH_MULTIPASS=0`; 5.2.2 has no multipass option. Two snapshot-specific tests then fail by design: the manifest test
(release versions are not a snapshot) and the introspection-path test (5.2.2 predates the `pgIntrospection_options`
hook it observes).

[`summary.json`](summary.json) holds the medians, ranges and versions behind these tables.
