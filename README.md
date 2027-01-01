# bloc

Fast lines-of-code counter written in [Blood](https://blood-lang.org). Counts 44.6M lines of the Linux kernel in **180 ms** — **2.7×–6.3× faster than `tokei`** and **2.7×–5.3× faster than `scc`**.

[![bloc launch video](docs/bloc-launch.gif)](https://github.com/oliynykmax/bloc/raw/main/docs/bloc-launch.mp4)

*Launch film rendered in 1080p60 with synthesized audio using [Bloodshot](https://github.com/anomalyco/bloodshot) ([watch full MP4](https://github.com/oliynykmax/bloc/raw/main/docs/bloc-launch.mp4)).*

## Benchmarks

Interleaved medians (7–9 runs after warmup, 14-core Linux, `.gitignore` enabled). `bloc` built with `BLOOD_CPU=native --opt 3 --lto thin` + PGO. Charts rendered with [vis.oliinyk.dev](https://vis.oliinyk.dev).

![bloc vs tokei benchmark](docs/benchmark-versus.png)

![bloc vs loc, tokei, scc table](docs/benchmark-table.png)

| Repo | Stack | Files | Lines | **bloc** | loc v0.5 | tokei v15 | scc v3.7 |
|---|---|---:|---:|---:|---:|---:|---:|
| **Linux** | C / Asm / Rust | 91,899 | 44.63M | **179.7 ms** | 372.4 ms | 575.6 ms | 950.2 ms |
| **VS Code** | TS / CSS / JSON | 19,644 | 7.13M | **34.7 ms** | 132.3 ms | 220.3 ms | 181.4 ms |
| **Cargo crates** | Rust / C / C++ | 11,008 | 6.98M | **30.6 ms** | 109.4 ms | 126.4 ms | 119.2 ms |
| **Go stdlib** | Go / Asm / C | 15,110 | 4.06M | **22.3 ms** | 80.8 ms | 65.3 ms | 109.8 ms |
| **CPython** | Python / C / RST | 5,094 | 3.03M | **19.9 ms** | 22.5 ms | 53.9 ms | 54.1 ms |

## How it works

- **Fused 64-byte SIMD scanner** (`counter.blood`): one pass of `2 × u8x32` computes newline, whitespace, comment-trigger, NUL, and non-ASCII masks simultaneously. Blocks without comment delimiters count lines and blanks in registers with zero buffer loads; pure-ASCII files skip UTF-8 validation.
- **Parallel `openat` walk** (`walker.blood`): work-stealing `DirFd` traversal matches extensions on raw `[u8]` bytes, opens files relative to the open directory fd, reuses one buffer per worker, and detects EOF from a single 64 KB short read.
- **No stragglers**: files `>= 64 KB` are deferred to a lock-free `Atomic<u64>` pass (one file per fetch) so flat directories of huge generated headers stay balanced across cores.

## Capabilities

- **153 languages** out of the box (including Blood, Rust, Zig, Go, TypeScript/JS `.mts`/`.cts`/`.cjs`, Python, Gleam, Glimmer, Odin, Mojo, Svelte, Vue, Astro, WGSL, HLSL, Metal, GraphQL, Typst, Nix, HCL) — run `bloc --languages`.
- **Accurate scanning**: string-literal-aware multiline comments, NUL-byte binary skipping, and embedded-language sub-parsing for Markdown fences and HTML/Vue/Svelte/Astro `<script>`/`<style>` blocks.
- **Formats & filters**: `table`, `json`, and `csv` (`-o`); `--files`, `--bytes`, `--commas`, `--compact`, `--sort`; `.gitignore` by default with `-u`/`-uu`, `--hidden`, `--no-ignore`, `-t/--types`, `--include`/`--exclude`, `--exclude-dir`, and `-d/--max-depth`.
- **Custom languages**: auto-loads `./bloc.toml` (or `--config <PATH>`).

## Build

```sh
BLOOD_CPU=native blood build --opt 3 --lto thin -o bloc
blood check && blood lint && blood test
```

For PGO:

```sh
BLOOD_CPU=native blood build --opt 3 --lto thin --pgo generate -o /tmp/bloc-pgo
LLVM_PROFILE_FILE=/tmp/bloc-%p.profraw /tmp/bloc-pgo . >/dev/null
llvm-profdata merge -o /tmp/bloc.profdata /tmp/bloc-*.profraw
BLOOD_CPU=native blood build --opt 3 --lto thin --pgo use=/tmp/bloc.profdata -o bloc
```

## Usage

```sh
bloc                                      # count current directory
bloc --bytes --commas --compact .         # compact table with byte totals
bloc -t Blood,rs,ts src/                  # filter by language or extension
bloc -o json .                            # JSON output (or -o csv)
bloc -uu --exclude-dir target -d 4 .      # ignore .gitignore, include hidden, max depth 4
```

### `bloc.toml`

```toml
hidden = false
no_ignore = false
exclude_dirs = ["vendor", "dist"]
sort = "code"

[[languages]]
name = "MyLang"
extensions = ["myl", "mylang"]
line_comment = "//"
block_start = "/*"
block_end = "*/"
```
