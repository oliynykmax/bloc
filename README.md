# bloc

A blazing-fast lines-of-code counter written in [Blood](https://blood-lang.org) — **2.7×–6.3× faster than `tokei`** and **2.7×–5.3× faster than `scc`** across large multi-language repositories.

![bloc vs tokei benchmark](docs/benchmark-versus.png)

## Benchmarks

Interleaved medians (7–9 runs after warmup) on a 14-core Linux machine with `.gitignore` enabled (`bloc` built with `BLOOD_CPU=native --opt 3 --lto thin` + PGO):

![bloc vs loc, tokei, scc table](docs/benchmark-table.png)

| Repository | Stack | Files | Lines | **`bloc` (Blood)** | `loc` v0.5 (Rust) | `tokei` v15.0 (Rust) | `scc` v3.7 (Go) |
|---|---|---:|---:|---:|---:|---:|---:|
| **Linux kernel** | C / Asm / YAML / Rust | 91,899 | 44.63M | **179.7 ms** | 372.4 ms *(2.07×)* | 575.6 ms *(3.20×)* | 950.2 ms *(5.29×)* |
| **VS Code** | TypeScript / CSS / JSON | 19,644 | 7.13M | **34.7 ms** | 132.3 ms *(3.81×)* | 220.3 ms *(6.35×)* | 181.4 ms *(5.23×)* |
| **Cargo crates** | Rust / C / C++ / Perl | 11,008 | 6.98M | **30.6 ms** | 109.4 ms *(3.58×)* | 126.4 ms *(4.13×)* | 119.2 ms *(3.90×)* |
| **Go stdlib** | Go / Asm / C / HTML | 15,110 | 4.06M | **22.3 ms** | 80.8 ms *(3.62×)* | 65.3 ms *(2.93×)* | 109.8 ms *(4.92×)* |
| **CPython** | Python / C / RST | 5,094 | 3.03M | **19.9 ms** | 22.5 ms *(1.13×)* | 53.9 ms *(2.71×)* | 54.1 ms *(2.72×)* |

*Benchmark charts rendered with [vis.oliinyk.dev](https://vis.oliinyk.dev).*

## Why it's fast

- **Single-pass 64-byte SIMD bitmask scanner** (`counter.blood`): loads `2 × u8x32` once per block to compute newline, whitespace, comment-trigger, NUL, and non-ASCII masks simultaneously. Blocks without comment delimiters count lines and blanks in registers with zero buffer loads, and pure-ASCII files skip UTF-8 validation.
- **Parallel `openat` traversal with zero per-file allocations** (`walker.blood`): work-stealing `DirFd` walk (`walk.StealWorker`) opens files relative to the open directory descriptor, matches extensions directly on raw `[u8]` slices, reuses one read buffer per worker, and detects EOF on a single 64 KB short read.
- **Two-phase straggler elimination**: files `>= 64 KB` are deferred to a lock-free `Atomic<u64>` 1-file-per-fetch pass so massive flat directories (like Linux's 188 MB `dcn/` headers) stay balanced across all cores.

## Features

- **153 built-in languages** including Blood, Rust, Zig, Go, C/C++, TypeScript/JS (`.mts`/`.cts`/`.cjs`), Python, Gleam, Glimmer, Odin, Mojo, Svelte, Vue, Astro, WGSL, HLSL, Metal, GraphQL, Typst, Nix, HCL, and more (`bloc --languages`).
- **String-literal-aware comment parsing** (C-style and non-C-style multiline languages) + **NUL-byte binary skipping**.
- **Embedded-language sub-parsing** (`embed.blood`) for Markdown/MDX fenced code blocks and HTML/Vue/Svelte/Astro `<script>`/`<style>` blocks.
- **Machine-readable output**: `-o table | json | csv`, plus `--files`, `--bytes`, `--commas`, `--compact`, and `--sort <column>`.
- **Flexible filtering**: respects `.gitignore`/`.ignore` by default, with `-u`/`-uu`, `--hidden`, `--no-ignore`, `-t/--types`, `--include`/`--exclude`, `--exclude-dir`, and `-d/--max-depth`.
- **Custom languages & defaults** via `bloc.toml` (auto-discovered in the working directory or passed via `--config <PATH>`).

## Build

Requires the [Blood](https://blood-lang.org) toolchain:

```sh
# Fast native release build
BLOOD_CPU=native blood build --opt 3 --lto thin -o bloc

# Optional: Profile-Guided Optimization (PGO)
BLOOD_CPU=native blood build --opt 3 --lto thin --pgo generate -o /tmp/bloc-pgo
LLVM_PROFILE_FILE=/tmp/bloc-%p.profraw /tmp/bloc-pgo . >/dev/null
llvm-profdata merge -o /tmp/bloc.profdata /tmp/bloc-*.profraw
BLOOD_CPU=native blood build --opt 3 --lto thin --pgo use=/tmp/bloc.profdata -o bloc
```

Run tests and lints:

```sh
blood check && blood lint && blood test
```

## Usage

```sh
# Count current directory (respects .gitignore)
bloc

# Show byte totals with commas in compact table mode
bloc --bytes --commas --compact .

# Filter to specific languages (names or extensions)
bloc -t Blood,rs,ts src/

# JSON or CSV output for CI / scripts
bloc -o json .
bloc -o csv --files src/

# Skip .gitignore (-u) or also include hidden files (-uu)
bloc -uu --exclude-dir target --max-depth 4 .

# List all 153 supported languages
bloc --languages
```

## Configuration (`bloc.toml`)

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
