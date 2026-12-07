# ProxPilot · Best-Node Assistant

[中文](README.zh-CN.md)

> Node probing · best-node switching · watch mode operation
> Supports Clash / mihomo-family clients (CuteCloud, VVCloud, FlClash, Clash Verge, Clash for Windows, etc.)

ProxPilot is a Windows command-line tool that solves common pain points of Clash-family proxy clients:

- **The node list is all green, but ChatGPT won't open** — a speed test only proves the tunnel is up, not that the node IP hasn't been hit by OpenAI/Cloudflare risk control;
- **A node dies mid-session**, but the policy group has a fixed selection and won't switch automatically;
- **Multiple proxy clients coexist**, and the system proxy often gets turned off when other software exits.

ProxPilot communicates directly with the locally running core API: concurrent node probing → real access verification one by one → best-node selection based on this round's verification tier and transparent reference score, with color output throughout and no need to open a browser.

During execution there is a **real-time progress indicator** (spinner + current step + elapsed time + completion count, e.g. `⠹ Probing nodes concurrently... 17/53 tested (8s)`); when output is redirected to a file/pipe it automatically degrades to static logs; set `PROXPILOT_SPINNER=1` to force it on. The git long-lived connection check (`--git-check`) also has progress: `⠹ Long-lived connection check: 5 concurrent samples, 3/5 done (2048 KiB each) (6s)`.

---

## Building

Windows x64 development, releases, and CI all use **Rust 1.99.0** (pinned in `rust-toolchain.toml`, auto-installed by rustup on first use). You need **MSVC 14.51.36231 or a compatible newer toolchain (Visual Studio 2026, including the Windows SDK)**; CMake, NASM, LLVM, and libclang are not required. The project bundles a BoringSSL static library and pre-generated Rust bindings matching `btls-sys 0.5.6`, which plain `cargo build` and `cargo test` use automatically. Older MSVC versions are not supported by this prebuilt package. Dependencies are committed directly with the source, with no Git LFS and no extra download scripts.

See [vendor/btls-sys/README.md](vendor/btls-sys/README.md) for local adaptations and dependency sources. Browser-fingerprint live-verification capability is retained; BoringSSL, SQLite, and the CRT are statically linked into the exe, so users need not install anything.

```
build.bat
```

The script first checks MSVC/SDK and native dependency SHA256, then runs `cargo build --release --locked`; it only accepts the exe reported by this run's Cargo JSON messages, copies it to **`bin\proxpilot.exe`**, and verifies the hash again. It supports `CARGO_TARGET_DIR`, Cargo target configuration, and `build.bat -Target x86_64-pc-windows-msvc`; build, location, or copy failures all return non-zero and never fall back to an old exe. The artifact statically links the CRT, so users do not need to install Rust or the VC++ runtime.

Manual build: `cargo build --release --locked` (the project-level `.cargo/config.toml` already configures crt-static).

`release.bat` by default only runs tests, builds, and packages a ZIP in `dist` with SHA256, version/commit metadata, and dependency license information; it does not commit or push code. Only `release.bat -PublishDraft` checks for a clean working tree, version/CHANGELOG, tag, GitHub login and remote, creates and pushes the version tag, then uploads to a **draft** Release. Any failure stops the process; an existing tag with the same name is not overwritten. The maintainer completes the official release after reviewing the draft.

`.github/workflows/ci.yml` validates on a clean Windows VS2026 runner with the pinned Rust 1.99.0, forbids invoking native library production tools, and runs a local fake core, cancellation/recovery acceptance checks, and script fault injection. Python is only used for development/CI testing; the exe does not depend on it.

## Quick Start

```
proxpilot check     :: Health check: whether the core is reachable, whether the system proxy is off, and whether ChatGPT is accessible
proxpilot fix       :: One-click best-node selection: concurrent probing → real verification → overall selection and confirmation
proxpilot watch     :: Watch mode: keep a working node, automatically repair when it breaks
proxpilot history   :: View this tool's recent measurements, no core online required
```

**Typical scenario**: ChatGPT suddenly won't open → run `proxpilot fix` (double-clicking the exe shows help), and after about 1 minute it automatically switches to a working node.

---

## Client Selection and Configuration

Built-in adaptations: `cutecloud`, `clash-verge`, `vvcloud`; `auto` is the automatic selection mode. Clash Verge first reads the named pipe in its running configuration and supports control interfaces with a secret. When VVCloud has no plaintext running configuration, it verifies the process identity and then probes common control ports; a custom port can be specified with `--api`. Hosted subscriptions may be encrypted, so node details only use readable plaintext configuration and core information, and missing fields remain unknown. Other compatible cores can have an HTTP interface specified via `--api`.

```powershell
proxpilot clients --supported
proxpilot clients
proxpilot check --client clash-verge --group VVCloud --dry-run
proxpilot scan --client clash-verge --group VVCloud
proxpilot check --client vvcloud --dry-run
proxpilot config set default-client vvcloud
proxpilot config set default-client clash-verge
proxpilot config show
proxpilot config set default-client auto
proxpilot config unset default-client
```

Selection order: `--api` → `--client` → `--detect` → saved default client → `auto` (auto-detect when the default is empty). `--detect` is equivalent to automatic selection; when the system proxy is on, there must be exactly one matching available core — if there is no match or multiple matches, it errors out directly and does not fall back to other clients. Only when the system proxy is off does it choose the single available core; multiple available cores must be specified explicitly. Explicit arguments can bypass a corrupted default configuration. Configuration is saved in `%APPDATA%\ProxPilot\config.json`; secrets are never saved. If unconfigured, or after `config unset default-client`, the default client remains empty — neither auto nor any client type is written; when a core connection is needed it auto-detects, and if it cannot uniquely determine the available client it errors and prompts you to specify one explicitly.

`--secret` overrides credentials in the target client's running configuration; `--proxy` overrides the mixed/HTTP/SOCKS ports provided by the target core. When repairing the system proxy it also corrects the target exit and preserves bypass rules; a SOCKS exit cannot serve as the Windows HTTP system proxy. No fixed default is set for policy groups, and no default group is saved. When `--group` is not passed, `check/scan/nodes/fix/use/watch` first read the policy group saved for the target client's current subscription and verify that the group actually exists in the live `/proxies`. CuteCloud / VVCloud read `currentProfileId` from their respective `shared_preferences.json`, and query `current_group_name` in that subscription's `database.sqlite` read-only; node selection follows the API's `now` and does not use stale nodes from the database to override the core. An explicit `--group` takes precedence and skips client memory. When there is no valid memory, `scan/nodes` use the deduplicated real nodes from the whole core, `check` only verifies the current proxy exit without batch speed tests; when a group can be uniquely identified its current selection is shown, and an ambiguous group does not block the exit health check; `fix/use/watch` still require a unique top-level business group (ignoring the synthetic `GLOBAL`) and prompt for explicit specification when ambiguous. Clash Verge and unknown clients do not read CuteCloud / VVCloud memory. `watch` re-reads the current subscription, saved group, and core state every round; an explicitly specified group is always fixed.

Clash Verge node switching applies to the current core; it does not modify `profiles.yaml`, which is managed by the GUI cache, and persistence after restart is handled by Clash Verge. CuteCloud and VVCloud are isolated per client and preferentially sync the SQLite selection memory recorded for that policy group in the current subscription; behavior after a client restart is still managed by the client itself. `watch` pins the client selected at startup and re-reads that client's running configuration each cycle to accommodate named-pipe changes after a restart. The CuteCloud hot-update control interface may not write back to `config.yaml`; when the configuration is temporarily unavailable, `watch` re-verifies the CuteCloud listening interface pinned in the previous round, the process identity, and the core state. If the interface is actually closed, it still reports it as unavailable — it does not enable it automatically or switch to another client.

`scan/nodes` determine `[Current]` based on the live proxy mode: in global mode they follow the selection chain of `GLOBAL`; in rule mode they follow the selection chain of the target group or the unique top-level business group, marking only the final real node — selections independently saved in other groups are not marked. Rule mode may use multiple business groups for different rules; when it cannot be uniquely determined, you are prompted to scope it with `--group`. In direct mode, unknown modes, or invalid selection chains, the current node is not guessed. `scan` separately shows the selection at scan start and this round's probe status, unaffected by the truncation of the top 30 rankings; failed probes and probes excluded after screening are explained separately.

`clients`, `scan`, `config show`, and `check --dry-run` do not change the system proxy or the current node. `use/fix/watch --dry-run` does not switch nodes either.

## Subcommand Details

### `history` / `history clear` — Measurement History

Measurements are stored in `%APPDATA%\ProxPilot\history.sqlite3`, isolated from proxy client databases. They are layered by client, confirmed configuration source, subscription, group, node, and test target; a confirmed configuration source's named pipe persists across restarts, while anonymous APIs are isolated by normalized endpoint. The database only stores irreversible identity/target fingerprints, timestamps, phases, availability, duration, and error categories — not original node names, user paths, full URLs, credentials, cookies, or response bodies. `history` displays aliases using fingerprint prefixes and lets you view the most recent 100 records offline.

At most 10000 records are kept, and data older than 30 days is cleaned up on write; expired records do not participate in queries or scoring. Initial-screening "response received" and web verification are recorded separately. When the database is locked, read-only, corrupted, or of an unsupported version, the current network operation continues with a notice that history is unavailable, and corrupted files are never silently replaced. If the selection or subscription changes during verification, results are not attributed to the old candidate.

`history clear` only cleans this tool's database, using a modification lock; it does not connect to the core or modify proxies, nodes, or client memory. `history clear --dry-run` only previews and does not delete records. `scan`'s default ranking still looks only at this round's latency; history does not replace current measurements.

### `check` — Health Check

Checks the following in order, with color output:

1. Whether the core's proxy port is available;
2. Whether the Windows system proxy is on (automatically re-enabled if turned off by other proxy software; use `--dry-run` to skip);
3. When a group is explicitly specified or read from the client's current group, show that group's current selection;
4. The actual reachability of the test URL (all `--samples` attempts must return HTTP 200 to pass).

`check` does not batch-probe other nodes and does not generate a latency ranking; use `scan` for batch speed tests. The current exit can be checked without an explicit policy group, and when a group can be uniquely identified its current selection is shown as well.

Exit codes: `0` current exit health check passed; `1` environment problem; `2` test URL unreachable.

### `nodes` / `info <node name>` — Node Information

```powershell
proxpilot nodes --client auto
proxpilot nodes --client auto --max-rate 1
proxpilot info "D-US2-Web-VideoBrowsing-1x" --client auto
```

`nodes` prefers the client's saved current group by default; when `--group` is specified it lists only that group's nodes; with no valid current group it lists the deduplicated real nodes from the whole core. The list includes core protocols, recognized multipliers and their sources, and name tags; it does not run speed tests or switch nodes. `info` can look up a global real node by exact name without requiring a unique policy group to be auto-selected; an explicit `--group` verifies membership.

Details are read from the target client's running configuration and downloaded subscription cache in its directory: inbound server, port, explicit transport, TLS, UDP, cipher, and TLS server name; the configuration file source is shown. Passwords, UUIDs, secrets, and subscription URLs are not shown. CuteCloud multipliers additionally support "multiplier hint" entries returned by the current core (e.g. `倍率提示|直连x1|中转x1|专线x2`): only explicit line-type labels separated by `|` in the node name are matched; `X1/X2` or "native" are not treated as multipliers; missing, conflicting, or unclear-type rules remain unknown. An explicit `--api` or an unknown client uses only information provided by the core; missing fields remain unknown, and the inbound address is not the final exit IP. Dedicated-line / residential / purpose / multiplier labels come only from the name and cannot prove the actual line type or website availability.

### `--max-rate <N>` — Cap the billing multiplier

```powershell
proxpilot scan --client auto --max-rate 1
proxpilot fix --client auto --max-rate 1
proxpilot watch --client auto --max-rate 1
proxpilot watch --client auto --max-rate 1 --optimize
```

Accepts a finite positive number, e.g. `1` or `0.5`. Only recognized multipliers not exceeding the cap are considered: an explicit multiplier in the node name takes priority, and CuteCloud can additionally match explicit line-type labels using the current subscription's multiplier hints. Unknown or conflicting multipliers are excluded and counted, not treated as 1x. Screening happens before probing and switching; `scan/fix/watch/nodes/use` share the same rule, and the limit is not relaxed when there are too few candidates. Restoring the original node after a failure is a rollback, and the original node may not meet the new limit.

By default `watch` keeps the working node; when the current node exceeds the limit or has an unknown multiplier, it prompts, and only the next failure repair or optimization enabled by `--optimize` selects a compliant candidate. `use` explicitly specifying an over-limit/unknown node will also be rejected. Placeholder entries (multiplier hints, renewal URLs, subscription addresses, remaining traffic, etc.) do not participate in probing or optimization as real nodes.

### `scan` — Node probing

By default it preferentially uses the current group saved by the client for **reachability probing**; when there is no valid current group, it probes the deduplicated real nodes of the entire core; when `--group` is specified, it probes only that group (the concurrency is twice the number of available logical CPU cores, capped at the number of nodes; the core dials each node to request the test URL), and lists the reachable set and latency.

Note: during the probing phase **any HTTP response counts as reachable** (including 403), so "reachable" ≠ "can open the webpage". Fast probing is only initial screening; whether the IP is subject to IP reputation blocking must be verified with `fix` real-world verification.

Probing failures summarize the cause based on actual evidence, such as control interface authentication, timeout, or an invalid response. Website real-world verification distinguishes TLS, DNS, proxy tunnel, timeout, and response truncation; when there is no HTTP response, no `HTTP 0` is generated. Unconfirmed transport failures remain "cause unknown" and are not directly attributed to IP reputation blocking.

Results are sorted by probe latency, showing at most 30 nodes, displayed in separate columns for rank, latency, multiplier, protocol, and node name; the latency unit is concentrated in the "Latency(ms)" header, and inline values are uniformly right-aligned. Values with latency ≤ 200ms are shown in green bold; 1x multiplier uses plain green `1×`, other multipliers are displayed normally, and an unknown multiplier is `?`. The current node is marked in yellow bold with the text `▶ Current`, and the selection, probe status, and rank at the start of the scan are shown separately, unaffected by the first-30 truncation. The protocol comes from the core API, `SS` / `SSR` are abbreviations for Shadowsocks / ShadowsocksR respectively; the dedicated line label is purple bold, the residential ISP label is blue, and line labels come only from the name and cannot prove the actual line or website availability.

Nodes whose names are explicitly marked with `1倍率`, `1.0倍率`, or `一倍率`, or identified as 1x by CuteCloud's current subscription hints, are listed in full in a separate list, not subject to the first-30 limit. The multiplier is recognized from the name first; a multiplier derived from subscription hints shows its source separately. Other clients do not apply the CuteCloud hint rules. Long names wrap according to the display width of Chinese characters and emoji, narrow terminals use a compact layout, and node names are not truncated. When output is redirected, text information such as current, multiplier, protocol, and line source is retained; the low-latency threshold is retained as explanatory text.

At the start, `scan` shows only the client, the core version, and the proxy exit; the complete control interface and configuration sources can be viewed with `clients`. Low latency only represents initial screening speed; actual accessibility still needs verification with `fix`.

Exit codes: `0` reachable nodes exist; `2` all unreachable; `1` environment problem (API read failure, etc.).

### `fix` — Select the best and switch (core)

Full workflow:

1. Check the core and system proxy (automatically repair abnormalities);
2. Read the nodes in the group, filtering out nested policy group items and fake proxy provider nodes (placeholder entries such as "remaining traffic" and "plan expiration");
3. Probe reachability using bounded adaptive or specified fixed concurrency;
4. Take the `--top` fastest-probed nodes, **switch and verify each one**: each node initiates `--samples` visits, and only if all are 200 does the webpage pass; when chatgpt.com returns 403, an additional API cross-check is performed. Take at most 5 passing nodes, **webpage passing takes precedence over IP-only passing**; within the same tier, sort by reference score, and on a tie compare this round's website time and node name;
5. Verify and read back the selected one again, then commit the selection and client memory;
6. When all fail, the operation is cancelled, or final confirmation fails, validate and restore the original direct selection; external modifications are preserved, and recovery failures are reported clearly and leave a record. Failure causes are classified by actual evidence such as website HTTP, proxy, TLS, and timeout.

The reference score uses human-assigned weights **success rate 50 / latency 25 / stability 15 / cost 10**, in the range 0–100. History is measured in units of one complete webpage verification, counted as a success only if all samples are 200, and final confirmation is recorded separately; candidate scoring reads history before writing this round's record. When there are fewer than 3 verifications, success rate and fluctuation use a neutral 0.5 prior; otherwise use the Laplace success rate `(success+1)/(total+2)`, the median of successful times, and MAD. The latency term is `1/(1+ms/500)`, stability is `1/(1+MAD/max(median,1))`, the cost for a known multiplier is `1/(1+multiplier)`, and an unknown cost is recorded as 0.

When a node passes IP-only and has no historical webpage time, the latency term uses a neutral 0.5; no 0ms is fabricated. No matter how good the history, a node that failed this round cannot be selected, and the reference score cannot cross this round's verification tier; it does not represent objective line quality. The output shows each score and the sample count, and `history` shows the historical basis using the same formula and marks that it does not represent current availability. `scan` still sorts by this round's initial-screening latency.

Exit codes: `0` switched or confirmed optimal; `1` environment problem; `2` no node passed verification.

### `use <node name>` — Manual switch

Switch to the specified node and verify it. Quote the node name when it contains spaces or emoji:

```
proxpilot use "🇭🇰 HK A2 | relay"
```

Exit codes: `0` selection verified and committed; `2` verification failed and original state restored; `1` environment, conflict, or recovery failure; cancellation is 130.

### `watch` — Watch mode

Runs in a loop (Ctrl+C to exit); in each `--interval` cycle:

- Core not running → skip and wait; system proxy turned off → automatically turn it on;
- Test URL abnormal → recheck and confirm after 5 seconds (to avoid occasional Cloudflare false positives), and on confirmed failure automatically run the full `fix` workflow;
- By default it keeps the current working node and does not proactively select the best at startup or on a schedule; even setting `--reopt` does not enable proactive selection.
- With `--optimize`, it attempts proactive optimization at startup and on `--reopt` cycles (default 7200 seconds). The original selection and candidates use the same `--samples` and website timeout rules; within the same tier, all of the following must hold: **reference score improves by at least 5 points, website time decreases by at least 20% and at least 100ms**. A higher verification tier can win; among IP-only passes, no webpage time gain is fabricated. Final confirmation must also still satisfy the gain condition, otherwise the original selection is restored.
- The minimum interval after an official selection change is 120 seconds, which a confirmed failure repair can bypass. After a candidate fails, it cools down for 600 seconds; when all candidates are in cooldown, the next retry time is reported, without repeated testing or silently clearing the cooldown. Control interface, parameter, or local state errors are not treated as node quality failures.
- After detecting a selection change outside its own operations, it adopts the new selection and pauses proactive optimization for 900 seconds, while resetting the optimization cycle; during the protection period a repair can still happen after two explicit failures. Changes to the client instance, subscription, or group reset old cooldowns and protect the new selection. Changes between the health check and the start of the transaction are also validated; if validation fails, the new selection is kept.
- `--min-switch-interval`, `--failure-cooldown`, and `--manual-hold` adjust the above protection durations in seconds; 0 disables the corresponding protection; manual changes still reset the proactive optimization cycle. Cycles, rechecks, protections, and cooldowns all use this process's monotonic clock. By default it does not hold a modification lock for the entire watch session; each actual modification is mutually exclusive separately.

Suitable for startup on boot:

```
proxpilot watch --interval 180
```

To proactively select the best node at startup and on a schedule:

```
proxpilot watch --optimize --interval 180 --reopt 7200
```

---

### `deps` — Development toolchain proxy health check

Checks one by one whether the registry endpoints of local development tools go through the proxy or direct, to answer "which tools is my proxy actually helping":

```
proxpilot deps
```

Example output:

```
  Proxy exit: 127.0.0.1:7890
  System proxy: 127.0.0.1:7890
  Environment proxy: Not set (tools that only read environment variables will go direct)

  Tool    Registry endpoint       Config source                Via proxy   Direct    Verdict
  npm     registry.npmjs.org      System proxy                 9ms         248ms     ✔ both work
  pip     pypi.org                System proxy                 8ms         1150ms    ✔ both work
  cargo   rsproxy.cn              ~/.cargo/config.toml         35ms        67ms      ✔ both work
  docker  registry-1.docker.io    System proxy                 8ms         -         ▲ proxy only
  maven   repo.maven.apache.org   Direct (no config)           9ms         217ms     ✔ direct available
  nuget   api.nuget.org           Direct (no config)           73ms        186ms     ✔ direct available
  github  github.com              ~/.gitconfig                 34ms        120ms     ✔ both work
```

The 14 probes (7 tools × two paths, proxy/direct) **run concurrently**, and the wall-clock time is the slowest one rather than the sum; progress is shown during probing (`… 8/14`), so there is no more "entering a command and freezing for several seconds with no output". A direct endpoint blocked by the firewall (such as `registry-1.docker.io`) is usually the slowest one and determines the total time; it can be capped with `--probe-timeout-ms` (for example, `--probe-timeout-ms 1500` reduces 4.1s on this machine to 1.6s, at the cost that slow endpoints may be misjudged as unreachable).

**Colors** (shown only in ANSI-capable terminals, automatically disabled for `--json` and redirected output):

- In the "Via proxy" and "Direct" columns, **green** means the handshake on that side is faster, and **red** means that path is unreachable (`-`); when both work, the slower side keeps the default color, so green always represents "the more preferable path". On a tie, the "Via proxy" column is judged faster.
- Verdict column: `✔ both work` / `✔ direct available` in green, `▲ proxy only` in yellow (reminding that it becomes unavailable as soon as the proxy stops), `✘ both unreachable` in red.
- Green **only indicates handshake speed**, not which path the tool actually uses — the actual path is determined by "Config source".

- **Config source**: where this tool reads network settings. "System proxy" means it follows Windows settings (WinINET); a displayed filename means it has **its own configuration file**, independent of the system proxy — `~/.gitconfig` may contain `http.proxy`, while `~/.cargo/config.toml` may contain a mirror replacement (on this machine it is the latter, unrelated to the proxy).
- `proxy_source` (JSON field) indicates the proxy source the tool **actually uses**: `system` (WinINET system proxy, the default for most tools), `environment` (`HTTP_PROXY`/`HTTPS_PROXY`, etc.), `own_config` (the tool's own configuration file, such as git's `http.proxy` or cargo's mirror), `direct` (no proxy configuration found).
- `own_config` counts only when the configuration file **actually exists**; if the file does not exist, it honestly falls back to `direct` and does not falsely report "own config".
- `reach` is the measured result of the two paths, proxy and direct: `both` means both paths work, `via_proxy` means only the proxy works (**these tools fail when the proxy is down**, marked `▲ proxy only` in the table), `direct` means direct works, `unreachable` means neither works.
- It only performs TCP reachability probing (443 port handshake), sends no business requests, does not read or write any tool configuration, and does not represent full business availability (for example, authentication and CDN origin fetch may still fail).
- Add `--json` for a stable machine-readable structure (`tools` indexed by tool name).

---

### `lifetime` — Quick connection lifetime probe

It only establishes a proxy tunnel, **sends not a single byte**, and observes how long it stays open. Used to quickly determine whether a node has a "connection lifetime cap" — that is the direct cause of git long-lived connections being intermittently good and bad — but it downloads no data and produces a result in a few seconds.

```
proxpilot lifetime
```

Example output:

```
  Proxy exit: 127.0.0.1:7890　Target: www.google.com:443　Observation window: 12 seconds
  ✘ Connection lifetime limited (4 of 6 tunnels were closed, clustered around 3.0 seconds)
  These tunnels sent no data throughout, so the disconnections are unrelated to transfer volume or transfer speed; the connection itself cannot survive this long (the disconnection times differ by at most 0 ms)
  ▲ This link's connection lifetime is short; long transfers are easily interrupted; try another node and retest
```

Verdicts:

| verdict | meaning |
|---------|---------|
| `cap_observed` | Multiple tunnels closed at the same moment (tolerance 400ms) → a fixed lifetime cap exists |
| `cap_variable` | Most tunnels closed but at inconsistent times → a lifetime cap exists, only with a different length each time |
| `no_cap_observed` | All survived within the observation window → no obvious lifetime cap |
| `inconclusive` | Too few or too scattered disconnections to judge |
| `unreachable` | Not a single tunnel could be established; the verdict does not reflect node quality |

- **Why "idle tunnels also getting closed" is important evidence**: no data flows through an idle tunnel, so the disconnection cannot be explained by "throttling" or "traffic quota exhausted" — only by "the connection itself cannot survive beyond a certain time". This corroborates the conclusion drawn from the transfer side by `--git-check`.
- It **does not verify TLS, download data, or represent real `git.exe` behavior** (that is what `represents: proxy_link` in the output means); to measure real transfer performance, still use `check --git-check`.
- Timing starts as soon as a tunnel is established; a tunnel still open at the end of the window is counted as surviving; `--json` outputs the survival milliseconds and verdict for each tunnel.
- Division of labor with `check --git-check`: `lifetime` takes about 3–12 seconds to give a direction (whether it is a lifetime issue), while `--git-check` spends tens of seconds to quantify (how much transferred, how many broken, how much throughput).

---

## All parameters

| Parameter | Default | Description |
|------|--------|------|
| `--max-rate <N>` | unlimited | Upper limit on recognized multipliers (from names or CuteCloud subscription hints); unknown multipliers are excluded; decimals are supported |
| `--group <name>` | client's current group / live fallback | Explicit specification takes priority; when omitted, the client's current group is read and validated first, `scan`/`nodes` fall back to all nodes in the core, `check` checks only the current exit, and switching falls back to the sole top-level business group |
| `--url <address>` | `https://chatgpt.com/` | Test URL. For optimized streaming you can set `--url https://www.youtube.com/`; for connectivity-only testing you can use `https://www.gstatic.com/generate_204` |
| `--client <type>` | saved value or auto | Explicitly specify cutecloud, clash-verge, vvcloud, or auto |
| `--api <address>` | target runtime config | Core external-controller address, e.g. `http://127.0.0.1:9097`. Use it to specify the target when multiple clients are online |
| `--secret <value>` | none | Auth key for the core API (required when the client has a `secret` set) |
| `--proxy <address>` | target core port | Proxy exit used by real-world verification traffic, selected by mixed / HTTP / SOCKS priority |
| `--top <N>` | `12` | Number of candidates that take part in real-world verification in `fix` (taken from the fastest probes first) |
| `--samples <N>` | `2` | Number of real-world verification samples per node. **All must return 200 to pass**; average latency takes part in this round's verification and scoring |
| `--concurrency <N>` | adaptive | When specified, a fixed limit of 1–256; automatic mode starts at up to 8 paths, with a cap of `min(CPU×2,32,nodes)` |
| `--probe-timeout-ms <N>` | `4000` | Initial screening timeout, range 100–120000 ms |
| `--verify-timeout-ms <N>` | `12000` | Overall budget for each webpage sample, shared by browser candidates, range 100–120000 ms |
| `--retries <N>` | `1` | Extra retries (0–3) for transport failures during initial screening, with 200/400/800 ms backoff; failed webpage samples are not retried |
| `--git-check` | off | Enable git long-lived connection detection: concurrently sample large-volume transfers within the same node, and only rank among the same verification level |
| `--git-url <address>` | `speed.cloudflare.com/__down?bytes=N` | Long-lived connection probe target. For a real GitHub scenario, `https://codeload.github.com/git/git/tar.gz/refs/heads/master` is recommended |
| `--git-bytes <N>` | `2097152` | Expected bytes and read cap for a single sample, range 1024–67108864 |
| `--git-samples <N>` | `6` | Number of concurrent samples, range 1–10; at roughly 44% failure rate, 6 samples give about 96% detection probability |
| `--git-timeout-ms <N>` | `15000` | Overall timeout for a single sample, range 100–120000 |
| `--git-first-byte-ms <N>` | `5000` | Time-to-first-byte timeout, must not exceed the overall timeout; used to distinguish "cut connection" from "stalled" |
| `--min-throughput-kbps <N>` | `200` | Throttling warning threshold; samples below this value are recorded as throttled |
| `--lifetime-host <host>` | `www.google.com` | Target host for `lifetime` probing, used only to establish a CONNECT tunnel, with no data downloaded |
| `--lifetime-samples <N>` | `6` | Number of idle tunnels established concurrently by `lifetime`, range 1–16 |
| `--lifetime-window-ms <N>` | `12000` | `lifetime` observation window, range 500–60000; if a tunnel is still alive beyond this duration, it is judged to have no cap |
| `--interval <seconds>` | `300` | Check interval for `watch` |
| `--optimize` | off | Proactively select the best at `watch` startup and on schedule; by default selection happens only after the current node's failure is confirmed |
| `--reopt <seconds>` | `7200` | Scheduled re-selection interval for `watch --optimize`; setting it alone does not enable proactive optimization |
| `--min-switch-interval <seconds>` | `120` | Minimum optimization interval after a formal selection change; explicit failure recovery can bypass it; 0 disables |
| `--failure-cooldown <seconds>` | `600` | Cooldown for failed candidates; global control or configuration errors are not counted as node failures; 0 disables |
| `--manual-hold <seconds>` | `900` | Protection for proactive optimization after a selection change outside the program; 0 disables, but still resets the cycle |
| `--dry-run` | off | Probe and report only, no switching and no repair (equivalent to `scan` under `fix`; under `check`, does not automatically enable the system proxy) |
| `--verbose` / `-v` | off | Show detailed explanations: basis and failure ratio of long-lived connection decisions, history store read/write errors, etc.; by default the terminal gives only a one-line conclusion and suggestion |
| `--no-system-proxy` | off | Keep the system proxy settings as-is, suitable for TUN or manually managed proxies; webpage verification still uses the specified exit |
| `--detect` | off | Automatically select the local client, equivalent to `--client auto`; overrides the saved default but not an explicit `--client` |

General note: all parameters involving node names or group names support Chinese characters and emoji; use quotes when they contain spaces.

`use` and `fix` commit the selection and client memory only after the target website passes final verification; on failure or Ctrl+C, the client, subscription, and current selection are validated, then the original state of this operation is restored. If an external program has already switched, restoration is skipped and the record is kept, without overwriting the new selection. Inter-program modifications use a file handle lock for the current user; read-only scans can still run concurrently.

The recovery record is stored encrypted with the current user's DPAPI on Windows in `%APPDATA%\\ProxPilot\\recovery.bin`. `proxpilot recover` only reads the record and requires no connection to the core; after a forced termination, `recover --retry` can validate the original client and retry recovery. Corrupt or conflicting records are kept; to confirm abandoning recovery, use `recover --discard` to delete only this tool's record. After a normal Ctrl+C/Ctrl+Break completes cleanup, exit code 130 is returned; verification failure returns 2; argument, core, state conflict, or recovery failure returns 1.

The standalone system proxy repair in `check/watch` also uses the modification lock and attempts conditional restoration on write failures. After a standalone proxy repair succeeds, a website rejection response does not undo the repaired proxy; in `fix`, proxy and node changes within the same transaction are restored together. Restoration does not modify existing bypass rules.

## Client detection

At startup, the client, runtime config source, API, version, and proxy exit are printed. `clients` reads the runtime config of the two adapted clients, then scans common control ports; only cores that pass API validation are treated as usable candidates, while erroneous candidates are kept for diagnostics. Clash Verge's named pipe takes priority over stale TCP configuration.

Automatic selection requires a unique matching usable core when the system proxy is on; if matching fails, use `clients` to inspect control interface status, or specify the target explicitly with `--client` / `--api`; when the system proxy is off, a unique usable core is required. The identity of the local interface is validated through process information; if a specific `--client` does not match an explicit `--api` identity, the operation is refused.

When the control interface of the client that owns the system proxy is unavailable, the program identifies the client via the listening process and its parent process and gives a corresponding hint. CuteCloud's hosted subscription mode hides the external controller and disables the control API; the program only reads the hosted status of the current subscription, and prompts you to switch to a normal (non-hosted) subscription on the "Configuration" page, then enable "External Controller" under "Settings → Basic Configuration" (default port 9090). The scan then targets nodes in the normal configuration. If you explicitly choose to scan Clash Verge, you can use `--client clash-verge scan`, in which case the scan targets Clash Verge nodes. If it is already enabled but still unavailable, restart the core or client, confirm the interface is available with `clients`, then run `scan`. If ownership cannot be confirmed, it is explicitly reported as unknown, without guessing from other open clients.

## How it works

```
proxy provider subscription → client (CuteCloud etc.) → mihomo core ← ProxPilot
                                       │
             GET /proxies              read nodes and policy groups
             GET /proxies/{node}/delay  have the core request the test URL via that node (initial screening)
             PUT /proxies/{group}       switch the selected node in the group
```

- **Initial screening and real-world verification are two different things**: a latency probe succeeds as long as any HTTP response is received (even 403 counts); real-world verification uses `wreq + BoringSSL` to make an HTTPS request through the specified proxy, read the full response body and time it; two 200s are required to count as "accessible". The core API retains `reqwest + rustls`.
- **git long-lived connections are a third dimension** (`--git-check`, off by default): short webpage requests all passing does not mean the node can sustain the tens of MB of continuous single-connection transfer required by `git clone/fetch`. Such nodes typically behave like "webpages say it works, git is hit-or-miss", with errors that look like SSL but are actually the peer closing TCP early.
  - Within a single node, **N samples run concurrently** (multiple independent connections to the same node); candidates are still processed serially because the core's selection is global state. N independent connections are N Bernoulli trials, and wall-clock time is about that of a single sample rather than N times as long.
  - Each sample is read frame by frame and counted, recording time-to-first-byte, bytes received/expected, throughput, and interruption point; if the body ends early after the response headers are received, it is recorded as an early interruption (not `HTTP 0`).
  - Attribution (aligned with gitpilot's criteria): early interruption → `cut`; complete but throughput below the threshold → `degraded`; TLS/DNS/connection establishment failure or zero-byte timeout → `unknown`, **not treated as a node quality problem**, to avoid blaming the node for environment anomalies.
  - When the disconnection times of multiple connections cluster tightly (tolerance 400 ms), it is judged `limited`, worded as "connection lifetime cap": disconnections happen at that moment regardless of how many bytes each has transferred, indicating the limit is on how long a connection can live, not on bandwidth. [`lifetime`](#lifetime--connection-lifetime-quick-probe) verifies the same thing from another angle—idle tunnels get disconnected too.
  - The result is **orthogonal to verification level**: it does not change `Webpage > IpOnly > Failed`, the 50/25/15/10 formula, or exit codes; it only breaks ties within the same level. When disabled, sorting and output are exactly as before.
  - A `check` stream result requires consistent before/after state snapshots (`stable`) to be attributed to that node; otherwise it is recorded as `unknown`, so a node that may have changed is not treated as a conclusion.
  - Annotated `represents: proxy_link`: it measures the **proxy link's** large-volume transfer capability, not real `git.exe` behavior (and is therefore unaffected by TLS credential issues in the probe process).
- **Browser fingerprint simulation**: `wreq-util` uses the Windows Chrome 149 profile by default, generating UA, Client Hints, TLS ClientHello, and HTTP/2 settings uniformly. Only when HTTP 403 is received with `cf-mitigated: challenge` does it try the macOS Safari 26 profile; after a candidate returns 200, subsequent samples in the same node verification prefer that profile. The two profiles have independent cookies, each sample tries at most two profiles, the overall timeout is 12 seconds, and timing includes candidate requests. gzip/Brotli/deflate/zstd decompression and up to 10 redirects are supported. Each request establishes a new connection to avoid reusing an old tunnel after switching nodes. Core API requests are explicitly direct, unaffected by system or environment proxies.
- **Dual-signal determination**: when `chatgpt.com` returns 403, an additional check of `api.openai.com/v1/models` is performed. 401 is treated as an alternative signal that the IP check passed, and tunnel stability is rechecked; 403 or a connection/transfer failure is judged a failure. Nodes that pass only the IP check rank after nodes verified as 200. Passing the API check does not guarantee browser accessibility, nor does it prove that a webpage 403 is necessarily caused by fingerprinting.
- **Simulation scope**: Chrome's network protocol characteristics can be simulated, but JavaScript or human verification is not executed, and elimination of Cloudflare 403 cannot be guaranteed. Website verification validates HTTPS certificates using built-in WebPKI root certificates; the core API's rustls uses system certificate verification. Website verification does not automatically trust enterprise-added root certificates.
- **Runtime dependencies**: `curl.exe`, `netstat`, `tasklist`, or other external commands are not invoked. HTTP/TLS, port/process identification, registry and selection record operations are performed by Rust libraries; Windows APIs and the system certificate store are still provided by the operating system, and the proxy core must still be running. SQLite and the CRT are statically linked into the exe. Building requires the Rust/Cargo and MSVC toolchains; the release script also uses Git and GitHub CLI (gh), which are not dependencies for users running the exe.
- The node source is entirely the live state of your proxy provider subscription in the core; ProxPilot does not save or parse the subscription.

## FAQ

**Q: Node speed tests are green, why won't ChatGPT open?**
The speed test link only proves tunnel connectivity. ChatGPT blocks by IP reputation, and proxy provider shared IPs are often subject to OpenAI/Cloudflare risk control (returning 403 or a human verification challenge), in which case the speed test is still green. Use `fix` to switch to a node verified as 200.

**Q: ChatGPT opens and speed tests are green, but git clone/fetch always fails?**
This means the node cannot sustain a long-lived connection, not a certificate or SSL backend problem. `fix`'s webpage verification only sends short requests and cannot reveal this dimension. First run `proxpilot lifetime` for a few seconds to confirm whether there is a connection lifetime cap, then use `proxpilot check --git-check` to see transfer-side behavior: if it shows "connection lifetime cap", use `proxpilot fix --git-check` to make selection include long-lived connection health in the ranking within the same level. For a real GitHub scenario you can add `--git-url https://codeload.github.com/git/git/tar.gz/refs/heads/master`. Errors like `curl 56`, `early EOF`, or `missing close_notify` that **fail quickly within seconds** almost certainly mean the node is cutting the connection; switching the SSL backend will not help.

**Q: How can I quickly confirm "whether the node cut the connection"?**
Run `proxpilot lifetime`. It only establishes idle tunnels and sends no data; if even such tunnels are disconnected at a fixed moment (e.g. 3 seconds), it means the link has a cap on connection lifetime; the disconnection moment is unrelated to how many bytes were transferred, so "throttling" or "traffic quota" cannot explain it. The whole process takes a few seconds, much faster than downloading several MB.

**Q: Why is `--git-check` off by default?**
It actually downloads data (by default 2 MiB × 5 concurrent samples), which has traffic and time costs. Keeping it off by default ensures existing commands' behavior, duration, and output are completely unchanged. Enable it explicitly only when troubleshooting git issues.

**Q: Will `--git-check` switch me from a "webpage-working node" to a worse one?**
No. Long-lived connections are only a tie-breaker **within the same webpage verification level**; `Webpage` always takes priority over `IpOnly`; the reference score formula and exit codes are unchanged. Only when all candidates have the same webpage level is long-lived connection health preferred.


HTTP clients and browsers differ in TLS fingerprint, cookies, and JavaScript execution capability, so a 403 may come from a Cloudflare challenge. ProxPilot cross-checks with `api.openai.com`, using 401 as an alternative signal that the IP check passed, but browser access still needs actual confirmation.

**Q: fix says "all candidates cannot open the webpage"?**
Look at the error categories in the output: it may be that the website returned a rejection status, or it may be a proxy, TLS, timeout, or transfer problem. An HTTP status alone is not enough to prove that the whole batch of IPs is under risk control.

**Q: Suddenly all webpages won't open, but `check` shows the core is fine?**
Most likely another proxy software exited and turned off the system proxy. `check`/`fix`/`watch` all automatically turn it back on.

**Q: After switching, it changes back to the original node after a while?**
Some clients reapply nodes according to their own selection records. After a successful commit, ProxPilot synchronizes a memory that can safely locate it; when an external selection change is detected, watch protects the new selection and resets the optimization cycle. To optimize again you can run `fix` explicitly; it cannot guarantee overriding configuration that the client keeps rewriting.

**Q: Want automatic daemon startup at boot?**
Put a shortcut to `bin\proxpilot.exe watch --interval 180` in the startup folder (`shell:startup`).

## Directory structure

```
proxpilot/
├── build.bat            compile and output to bin\
├── bin\proxpilot.exe    build artifact (single file, static CRT)
├── .cargo/config.toml   project-level build config (crt-static)
└── src/
    ├── main.rs          CLI entry and subcommands
    ├── detect.rs        automatic client/backend detection
    ├── procinfo.rs      process identification (port → PID → client name)
    ├── mihomo.rs        Clash/mihomo API client
    ├── http.rs          reqwest core client and wreq browser fingerprint verification
    ├── checker.rs       node probing, real-world verification, optimized switching
    ├── appstate.rs      synchronize CuteCloud / VVCloud selection records
    ├── sysproxy.rs      system proxy (registry + WinINET)
    └── ui.rs            colored output
```

`scan`'s reachability ranking and 1x list show the protocols provided by the core API, plus direct, relay, dedicated line, and residential ISP labels explicitly marked in node names; dedicated line labels are shown in bold purple and preserved in redirected output. Name labels are only provider declarations, not verified by real-world testing, and line/exit types are not inferred from protocols or multipliers.
`proxpilot scan --json` outputs complete local results, and `watch --json` outputs NDJSON events; these local results can contain node names. `proxpilot diagnose --output diagnostic.json` generates a shareable anonymous read-only diagnostic, without batch speed testing or uploading; overwriting a file requires explicit `--overwrite`. A single exe only marks native dependency verification at build time; if source dependency packages are present in the current directory, the file verification scope is reported separately.
`proxpilot browse` requires an interactive terminal and provides filtering by keyword, protocol, multiplier, and name label, as well as pagination, details, refresh, and scanning. Use the ID from the current list to select a node; confirmation defaults to cancel; explicit confirmation under `--dry-run` also does not switch. Core, subscription, members, and current selection are revalidated both before and after confirmation; after an external selection change, refresh is required.

---

## License

This project is released under the [MIT License](LICENSE).

Release packages also contain third-party dependency license files under `licenses/` (including BoringSSL and the individual crates); these govern their respective dependencies and are independent of this project's MIT license.
