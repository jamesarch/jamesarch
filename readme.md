# Hi, I'm jamesarch 👋

I keep large systems running, and I build the tools I wish I had.

**10 years in infrastructure, 8 of them fully remote.** Day to day I look after a platform of 19,000+ nodes around the world. In my own time I write open source in Rust.

## Things I've built

### 📦 [ArtifactX](https://github.com/artifactx-rs/artifactx)
Your own Linux app store in one small program. It packs your software for Debian, Red Hat, Alpine and Arch, signs it, and serves it to your machines.

> Its packaging library, [`arx-pack`](https://crates.io/crates/arx-pack), is used by [**pgrx**](https://github.com/pgcentralfoundation/pgrx), the popular toolkit for writing PostgreSQL extensions in Rust, to build its Debian and Red Hat packages.

### ⚡ [createrepo_rs](https://github.com/artifactx-rs/createrepo_rs)
A Rust replacement for the standard tool that indexes Red Hat package repositories. Same output, much less memory, nothing else to install.

### 🌐 [browser-autos](https://github.com/browser-autos/browser-autos)
A web browser you control through an API, ready to run in the cloud.

## Giving back

- Taught Rust's [RPM library](https://github.com/rpm-rs/rpm-rs/pull/345) to read huge packages without loading them into memory
- Small documentation fixes for Kubernetes, Nushell, Aya and Actix

## At work

- **Control plane for 19,000+ nodes.** Designed and run by me, built in Rust. All three replicas together hold every connection on about 0.3 CPU cores and 2 GB of memory in steady state.
  - Agents dial out, so it reaches machines behind NAT.
  - Existing Ansible playbooks run through it unchanged, with one line in the inventory.
  - Graceful drain keeps rolling upgrades under one second of downtime per agent.
- **Query gateway over 13 billion log rows.** Translates Elasticsearch queries into ClickHouse SQL, so Kibana keeps working on a much cheaper store.
- **Root cause of silently incomplete queries.** Dashboards looked healthy while queries skipped part of the data. I traced it to a wrong shard topology, fixed it, and turned the check into an alert.
- **Performance and cost.** Cut a monitoring system's CPU use by two thirds, and one service's memory by almost 90% by replacing its allocator.

Mostly with Rust, Go, Python, Kubernetes, ClickHouse and Ansible. AI agents write much of the code; I find the problem, decide the design and check that it really works.

📍 China · remote · open to teams anywhere
