```
$ whoami
jamesarch — SRE / Platform Engineer
10 yrs infra · 8 yrs remote · China
```

---

```
$ ls ~/oss/
```

**[`artifactx`](https://github.com/artifactx-rs/artifactx)** — build packages and host signed apt / yum repos, in Rust  
`.deb` `.rpm` `.apk` `.pkg.tar.zst` from one TOML manifest · single static binary  
[`arx-pack`](https://crates.io/crates/arx-pack) builds the deb / rpm packages in [`cargo pgrx package`](https://github.com/pgcentralfoundation/pgrx)

**[`createrepo_rs`](https://github.com/jamesarch/createrepo_rs)** — Rust RPM repo metadata generator  
`thread::scope` + `crossbeam` parallel scan · in-memory SQLite · single `VACUUM INTO` flush  
254 pkg: `10.5s → 0.078s` (~130×) · musl static · `.deb` `.rpm` debian-src · 4 MB scratch docker  
packaged in COPR / AUR / Debian

**[`browser-autos`](https://github.com/browser-autos/browser-autos)** — cloud-native headless browser automation API  
TypeScript · multi-arch Docker (`browserautos/browser-autos`)

**[`ghostty-patched`](https://github.com/jamesarch/ghostty-patched)** — personal ghostty build  
`new_tab_with_command` · `link-file` · concurrency deadlock fix on link-click

```
$ gh pr list --author jamesarch --state merged
code      rpm-rs/rpm-rs#345 (streaming PackageReader)
docs      kubernetes/website  nushell.github.io  aya-rs/book  actix/examples  rust-course
```

---

```
$ cat ~/notes/ops

monitoring   sized zabbix caches by measured use            → cpu 36 → 12 cores, same throughput
clickhouse   4 shards were set up as 2 shards × 2 replicas  → no more missing rows, 19 TB freed
memory       glibc arena fragmentation, moved to mimalloc   → 2000 → 250 MiB per pod
websocket    single instance → multi-replica with drain     → agents reconnect in under 1 s on deploy
```

---

```
$ cat ~/.config/stack

lang       rust · go · python · shell
platform   kubernetes · docker · ansible · opentofu · vsphere
observe    zabbix · victoriametrics · clickhouse · grafana · vector
network    wireguard · quic · mtls · netfilter

$ cat ~/.config/approach

working with ai:
  agents write much of the code
  i find the problem · decide the design · verify in production

prefer boring reliability over clever fragility
prefer static binaries over dependency piles
prefer observable failures over silent magic
prefer terminal workflows over dashboards

$ echo $LOCATION
China · full-remote · open to overseas / async-first
```
