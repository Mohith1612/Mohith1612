# Mohith N

**Backend & systems engineer** · storage, distributed systems, reliability

I build the durable, concurrent layer that sits underneath applications, and I like knowing exactly how it behaves when pushed past its limits. Founding Engineer at SiteSmart. B.Tech in Computer Science, Dayananda Sagar University (2025).

[Portfolio](https://mohith16.com) &nbsp;·&nbsp; [Blog](https://blog.mohith16.com) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/Mohith16) &nbsp;·&nbsp; mohith.work16@gmail.com

---

### Open source

40 merged PRs upstream, across Canonical projects, the floci AWS emulator and typeshed.

**[floci](https://github.com/floci-io/floci)** &nbsp;·&nbsp; local AWS emulator &nbsp;·&nbsp; `Java` &nbsp;·&nbsp; [22 merged](https://github.com/floci-io/floci/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)
- DynamoDB performance: [partition-scoped queries](https://github.com/floci-io/floci/pull/6668) and [no full-table copy in memory mode](https://github.com/floci-io/floci/pull/6915)
- ECS [capacity-provider strategies](https://github.com/floci-io/floci/pull/5500) and [ephemeral task volumes](https://github.com/floci-io/floci/pull/5511), plus fixes across Cognito, S3, SQS, EventBridge, RDS, EMR and Glue

**[cloud-init](https://github.com/canonical/cloud-init)** &nbsp;·&nbsp; Canonical &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; [11 merged](https://github.com/canonical/cloud-init/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)
- Fixed account unlock [wiping the user's password hash](https://github.com/canonical/cloud-init/pull/7191) when `passwd -u` wrote to stderr
- Fixed `lstrip()` prefix bugs that [dropped BSD device labels](https://github.com/canonical/cloud-init/pull/7417) and [mangled IPv6 scopes](https://github.com/canonical/cloud-init/pull/7421); type annotations across networking, datasources and templating

**[ops](https://github.com/canonical/operator)** &nbsp;·&nbsp; Canonical's Juju charm framework &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; [2 merged](https://github.com/canonical/operator/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)
- `ops.testing` fixes: [action results copied, not shared](https://github.com/canonical/operator/pull/2921), and [`exec()` writer errors surfaced from `wait()`](https://github.com/canonical/operator/pull/3071)

**[LXD](https://github.com/canonical/lxd)** &nbsp;·&nbsp; Canonical &nbsp;·&nbsp; `Go` &nbsp;·&nbsp; [1 merged](https://github.com/canonical/lxd/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged)
- [Test coverage for CA-signed server certificates with `client.ca`](https://github.com/canonical/lxd/pull/19480) in `lxc remote add`

Also: [typeshed](https://github.com/python/typeshed/pulls?q=is%3Apr+author%3AMohith1612+is%3Amerged) (3 merged, `docker` stub types) &nbsp;·&nbsp; [SigNoz dashboards](https://github.com/SigNoz/dashboards/pull/397) (Node Exporter dashboard)

**In review:** LXD [#19483](https://github.com/canonical/lxd/pull/19483) (profile IDs in one query), [#19510](https://github.com/canonical/lxd/pull/19510) (PowerStore cleanup) &nbsp;·&nbsp; cloud-init [#7050](https://github.com/canonical/cloud-init/pull/7050) (`ssh_import_id` on the default user), [#7009](https://github.com/canonical/cloud-init/pull/7009) (ConfigDrive `dsmode` docs)

---

### Projects

**[WAL Engine](https://github.com/Mohith1612/wal)** &nbsp;·&nbsp; `Go`<br>
A crash-consistent write-ahead log: segmented append-only storage, CRC32C corruption detection, group commit with strict LSN ordering, and checkpoint-assisted recovery. 90+ tests, including fault injection and chaos testing.

**[Distributed Job Queue](https://github.com/Mohith1612/job-queue-system)** &nbsp;·&nbsp; `Python` `FastAPI` `Redis` `PostgreSQL` `Kubernetes` &nbsp;·&nbsp; [Live](https://queue.mohith16.com)<br>
Priority queue with jittered exponential-backoff retries, idempotent requests, per-job timeouts and worker crash recovery. Load-tested with k6 to find the worker-throughput ceiling.

**[Collaborative Canvas](https://github.com/Mohith1612/canvas)** &nbsp;·&nbsp; `TypeScript` `Yjs` `uWebSockets.js` &nbsp;·&nbsp; [Live](https://canvas.mohith16.com)<br>
Real-time multi-user whiteboard using CRDTs over a binary WebSocket protocol, with per-socket backpressure and measured degradation under load.

---

### Tech

**Languages:** Go · Python · TypeScript · Java · SQL<br>
**Infrastructure:** Linux · Docker · Kubernetes · PostgreSQL · Redis · Prometheus · k6 · GitHub Actions · AWS

I write about storage internals, performance and real-world debugging at **[blog.mohith16.com](https://blog.mohith16.com)**.
