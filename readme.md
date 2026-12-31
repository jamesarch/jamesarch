# Hi, I'm jamesarch 👋

I keep large systems running, and I build the tools I wish I had.

**10 years in infrastructure, 8 of them fully remote.** Day to day I look after a platform with thousands of servers around the world. In my own time I write open source in Rust.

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

- **One control room for thousands of machines.** I designed and wrote the system, in Rust, that manages servers all over the world, even behind home routers. Updating it interrupts them for less than a second.
- **Search across billions of log lines.** I built the gateway that lets a familiar search screen run on a much cheaper database.
- **The bug nobody saw.** Reports looked fine, but the database was quietly leaving out part of the data. I traced it to the cause, fixed it, and added an alarm so it can't come back unnoticed.
- **Doing more with less.** I cut a monitoring system's CPU use by two thirds, and one service's memory by almost 90%.

Mostly with Rust, Go, Python, Kubernetes, ClickHouse and Ansible. AI agents write much of the code; I find the problem, decide the design and check that it really works.

📍 China · remote · open to teams anywhere
