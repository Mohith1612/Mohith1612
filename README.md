# Mohith N

Backend and systems engineer focused on **storage, distributed systems, and reliability**. I like building the durable, concurrent, failure-tolerant layer that sits underneath applications — and understanding exactly how it behaves when pushed past its limits.

B.Tech in Computer Science, Dayananda Sagar University (2025). Currently Founding Engineer at SiteSmart.

---

### Featured projects

**[WAL Engine](https://github.com/Mohith1612/wal)** &nbsp;·&nbsp; `Go`<br>
A crash-consistent Write-Ahead Log engine: segmented append-only storage, CRC32C corruption detection, concurrent group commit with strict LSN ordering, and checkpoint-assisted crash recovery. Validated with 90+ tests including fault injection and chaos testing. Models the durability internals found in systems like PostgreSQL WAL and RocksDB.

**[Distributed Job Queue](https://github.com/Mohith1612/job-queue-system)** &nbsp;·&nbsp; `Python` `FastAPI` `Redis` `PostgreSQL` `Kubernetes` &nbsp;·&nbsp; [Live](https://queue.mohith16.com)<br>
A priority job queue with exponential-backoff-with-jitter retries, idempotent request handling, per-job execution timeouts, and worker crash recovery. Multi-queue Redis scheduling, PostgreSQL-backed job state, and a Kubernetes (kind) deployment. Load-tested with k6 to find the worker-throughput scaling ceiling.

**[Collaborative Canvas](https://github.com/Mohith1612/canvas)** &nbsp;·&nbsp; `TypeScript` `Yjs` `uWebSockets.js` &nbsp;·&nbsp; [Live](https://canvas.mohith16.com)<br>
A real-time multi-user whiteboard using CRDTs over a binary WebSocket protocol, with per-socket backpressure handling and measured graceful degradation under load.

---

### Open source

**[floci](https://github.com/floci-io/floci)** &nbsp;·&nbsp; `Java` &nbsp;·&nbsp; local AWS emulator &nbsp;·&nbsp; [22 merged PRs](https://github.com/floci-io/floci/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
DynamoDB performance work: [querying only the requested partition](https://github.com/floci-io/floci/pull/6668) and [keeping the live item map instead of copying the table](https://github.com/floci-io/floci/pull/6915) in memory mode. Also [ECS tasks through capacity provider strategies](https://github.com/floci-io/floci/pull/5500), [ephemeral task volumes](https://github.com/floci-io/floci/pull/5511), Cognito auth flows, S3 multipart validation, and pagination fixes across SQS, EventBridge, and API Gateway, and [letting the RDS master user install supported untrusted PostgreSQL extensions](https://github.com/floci-io/floci/pull/10873). More recently, [filling in EMR application versions from the release catalog in `DescribeCluster`](https://github.com/floci-io/floci/pull/11479), [paging Glue `QuerySchemaVersionMetadata` by `MaxResults` and `NextToken`](https://github.com/floci-io/floci/pull/11503), and [encoding a missing response member as null in CBOR, matching the JSON protocol](https://github.com/floci-io/floci/pull/11475).

**[cloud-init](https://github.com/canonical/cloud-init)** &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; Canonical &nbsp;·&nbsp; [11 merged PRs](https://github.com/canonical/cloud-init/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
Fixed [unlocking an account wiping the user's password hash whenever `passwd -u` printed unrelated stderr](https://github.com/canonical/cloud-init/pull/7191) and [BSD device lookups silently missing labels like `BACKUP` or `EFI` because `lstrip()` was used to drop a prefix](https://github.com/canonical/cloud-init/pull/7417), then [the same `lstrip()` bug mangling IPv6 scopes in `ifconfig` parsing](https://github.com/canonical/cloud-init/pull/7421), plus type annotations across the networking, datasource, and templating modules.

**[typeshed](https://github.com/python/typeshed)** &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; [3 merged PRs](https://github.com/python/typeshed/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
Return types for the `docker` library stubs.

**[ops](https://github.com/canonical/operator)** &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; Canonical's Juju charm framework &nbsp;·&nbsp; [2 merged PRs](https://github.com/canonical/operator/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
Fixes to the `ops.testing` harness: [action results are now copied instead of shared](https://github.com/canonical/operator/pull/2921), and [errors from `exec()` writers surface from `wait()`](https://github.com/canonical/operator/pull/3071).

**[LXD](https://github.com/canonical/lxd)** &nbsp;·&nbsp; `Go` &nbsp;·&nbsp; Canonical &nbsp;·&nbsp; [1 merged PR](https://github.com/canonical/lxd/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
[A test that a CA-signed server certificate plus `client.ca` lets `lxc remote add` skip the certificate prompt](https://github.com/canonical/lxd/pull/19480).

**[SigNoz dashboards](https://github.com/SigNoz/dashboards)** &nbsp;·&nbsp; observability &nbsp;·&nbsp; [1 merged PR](https://github.com/SigNoz/dashboards/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)<br>
[A Prometheus Node Exporter dashboard](https://github.com/SigNoz/dashboards/pull/397) for metrics ingested through the OpenTelemetry Collector, covering CPU, memory, filesystem, disk, network, and load.

In review: LXD ([resolving instance profile IDs in a single query](https://github.com/canonical/lxd/pull/19483) and [PowerStore volume cleanup](https://github.com/canonical/lxd/pull/19510)) · cloud-init ([honoring `ssh_import_id` on the default user](https://github.com/canonical/cloud-init/pull/7050) and [correcting the documented config drive `dsmode` default](https://github.com/canonical/cloud-init/pull/7009))

---

### Writing

I write about storage internals, performance engineering, and real-world debugging at **[blog.mohith16.com](https://blog.mohith16.com)**.

---

### Tech

**Languages:** Go · Python · TypeScript · SQL<br>
**Infrastructure & tools:** Linux · Docker · Kubernetes · PostgreSQL · Redis · Prometheus · k6 · GitHub Actions · AWS

---

### Reach me

[LinkedIn](https://linkedin.com/in/Mohith16) &nbsp;·&nbsp; [Portfolio](https://mohith16.com) &nbsp;·&nbsp; mohith.work16@gmail.com
