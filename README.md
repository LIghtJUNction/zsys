# zsys

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1455030548.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872192280&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

A composable system-information engine for Rust, with **zero third-party runtime dependencies**. Collect only the information you need, retain sampling state, and read snapshots through borrowed views.

The native system-information backend is **Linux**. CPU, memory, processes, filesystems, block I/O, networks, and optional sysfs hardware information are implemented. Windows, macOS, and other targets currently expose the portable counter models and parsers; their native collectors remain future work. See [platform support](docs/platforms.md).

On Windows, the default `std` feature also provides handle-based private file
inspection and protection through `windows::privacy`. See the [Windows security
contract](docs/platforms.md#windows-private-file-security) for the separate
read-only, DACL-only and exclusive-creation operations.

## Run it

From a checkout, with Rust **1.95 or newer**:

```sh
cargo run --release --example basic
cargo run --release --example cadence
```

The current development version is `0.1.2`. The registry installation uses:

```toml
[dependencies]
zsys = "0.1"
```

Check [crates.io](https://crates.io/crates/zsys) and [GitHub Releases](https://github.com/LIghtJUNction/zsys/releases) for completed publications. Before publication, or when developing from this checkout, use `zsys = { path = "../zsys" }` instead.

```rust
use std::time::Duration;
use zsys::System;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut system = System::new();
    system.refresh_cpu()?;
    system.refresh_memory()?;
    system.refresh_processes()?;

    std::thread::sleep(Duration::from_millis(250));
    system.refresh_cpu()?;
    system.refresh_processes()?;

    println!("CPU: {:?}%", system.cpu().and_then(|c| c.aggregate_busy_percent()));
    if let Some(memory) = system.memory() {
        println!("Available memory: {} bytes", memory.counters.available_bytes);
    }
    for process in system.processes() {
        println!(
            "{} {} RSS={} CPU={:?}% {:?}",
            process.id.pid,
            String::from_utf8_lossy(&process.name),
            process.memory_bytes,
            process.cpu_percent,
            process.availability,
        );
    }
    Ok(())
}
```

The first CPU observation establishes a baseline and reports `None` for usage. The sleep belongs to the application: collectors create no background threads and impose no hidden refresh interval. Detailed timing, error, and counter semantics are documented in [sampling semantics](docs/semantics.md).

## Choose a collector

Each type below can be used without constructing `System`. Linux collectors live in `zsys::linux`.

| Collector | Explicit operations | Returned information |
|---|---|---|
| `CpuCollector` | `refresh`, `refresh_frequencies` | Aggregate and online logical CPU counters, utilization, optional scaling frequency |
| `MemoryCollector` | `refresh`, `snapshot` | RAM and swap counters, freshness, legacy availability-estimate flag |
| `Processes` | `enumerate_pids`, `refresh`, `refresh_pid`, `details` | Retained PID table, identity, lifecycle changes, CPU/RSS, optional executable/arguments/UIDs/GIDs |
| `DiskIoCollector` | `refresh`, `iter`, `get` | Device and partition counters, byte deltas, I/O timings |
| `Filesystem` | `refresh`, `capacity`, `last_error` | Capacity and inode counters for one path |
| `Mounts` | `refresh`, `iter_mut`, `refresh_capacities` | Mount discovery, decoded paths, filesystem types, explicitly requested capacities |
| `Networks` | `refresh_counters`, `refresh_details`, `refresh` | Traffic counters; separately refreshed addresses, flags, MAC, MTU, optional link speed |
| `Hardware` | `refresh_inventory`, `refresh_info`, `refresh_temperatures`, `refresh_gpus` | DMI descriptions, thermal/hwmon readings, DRM identification and available driver telemetry |

For example, process details are an independent operation:

```rust
use zsys::linux::{Detail, DetailOptions, Processes};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut processes = Processes::new()?;
    let pid = std::process::id();
    let identity = processes.refresh_pid(pid)?.id;
    let details = processes.details(pid, DetailOptions::all())?;
    if details.id == identity {
        if let Detail::Value(path) = details.executable {
            println!("{}", path.display());
        }
    }
    Ok(())
}
```

`System` lazily owns the CPU, memory, process, network, disk-I/O, and mount collectors. Its `refresh_basic` samples CPU, RAM, processes, network counters, and block I/O in sequence. Each module keeps its own freshness; a combined refresh is not an atomic kernel snapshot. Hardware and potentially blocking filesystem-capacity queries remain explicit.

Collectors reuse retained storage as the sampling workload stabilizes. New objects, larger files or fields, discovery, and owned detail results can allocate. Retained capacity reflects earlier workload peaks until the collector is dropped; allocation measurements must state their warm-up and refresh scope.

## Portable core

```toml
[dependencies]
zsys = { version = "0.1", default-features = false }
```

| Feature | Meaning |
|---|---|
| No features | `no_std` counter types, delta calculations, procfs parsers, `Sample`, `SystemSnapshot`, and `Cadence`; no allocator required |
| `alloc` | `no_std` configuration with the allocation capability enabled; it does not enable OS access or add separate collectors |
| `std` — default | Enables `alloc`, Linux native collectors and Windows private file security on their respective platforms |
| `dylib` | Allocation-free Linux/macOS/Windows native library loading; independent of `std` and `alloc` |

Core APIs include `cpu::CpuTimes`, `memory::Memory`, `process::{ProcessId, ProcessCounters, ProcessState}`, `disk` and `network` counter/parser types, and `sampling::Cadence`. Parsing operates on caller-provided bytes; the core does not open files. Generate the complete API reference with `cargo doc --no-deps --all-features --open`.

## Shared native library loading

The opt-in `dylib` feature provides the system boundary used by Project Z plugin runtimes. It opens trusted libraries, resolves raw symbol addresses and explicitly closes references without requiring `std`, a Rust allocator or another crate. The wrapper does not allocate Rust memory; the OS loader and native initializers can allocate their own memory.

```toml
zsys = { version = "0.1.2", default-features = false, features = ["dylib"] }
```

`dylib::Library` keeps the native mapping loaded when its Rust handle is dropped. Its unsafe `close` operation is only valid after all code, data, callbacks and background work requiring that reference have stopped. The narrow path API accepts `CStr`; Windows also provides validated UTF-16 `open_wide`. Unsupported targets and static musl builds return `dylib::Error::Unsupported`. This capability does not add Windows/macOS telemetry collectors.

The native CI jobs compile a separate shared library and exercise symbol calls, duplicate image references, explicit close and retained mappings in a child process. Current execution evidence belongs to the corresponding CI run.

## Measure before making a claim

[**BENCHMARKS.md**](BENCHMARKS.md) contains the comparison scope, measurements, raw-data locations, and limitations. The independent [benchmark package](benchmarks/) pins **sysinfo `=0.40.4`** as a benchmark dependency. The published measurements in BENCHMARKS.md retain their original sysinfo 0.40.3 baseline; updating this pin does not refresh those measurements. The library itself does not depend on sysinfo, libc, Rayon, or a procfs wrapper crate.

```sh
cargo build --locked --release --manifest-path benchmarks/Cargo.toml
python3 benchmarks/run.py --output benchmark-results/local --samples 1000
```

Use a new output directory for each run. The harness retains raw samples, environment metadata, distribution statistics, Rust allocation accounting, and process peak RSS. CPU samples with a real sampling interval and rapid calls that may return cached sysinfo values are separate cases. Large-process tests depend on the host's PID and memory limits; consult the report for the scales actually executed.

## Validation and release

```sh
cargo fmt --all -- --check
cargo test --locked --all-features
cargo test --locked --no-default-features
cargo check --locked --no-default-features --features alloc
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo doc --locked --no-deps --all-features
python3 scripts/check-package.py
```

The Python scripts require Python 3.11 or newer. [CI](.github/workflows/ci.yml) defines stable/MSRV checks, bare-metal `no_std`, WASM core, Linux x86_64/aarch64, glibc/musl distributions, Windows/macOS core builds, native C-ABI checks, and benchmark builds. [Resource soak](.github/workflows/soak.yml) keeps a process collector alive for the requested duration. Current execution results belong to [Actions](https://github.com/LIghtJUNction/zsys/actions), not to a static support claim.

The [Release workflow](.github/workflows/release.yml) runs on `main`. Manual dispatch accepts `none`, `patch`, `minor`, or `major`; changes to the package manifest or release workflow on `main` also start validation for the checked-in version. Configure repository secret **`CARGO_REGISTY_TOKEN`**, the requested spelling. It takes precedence; **`CARGO_REGISTRY_TOKEN`** is also accepted as a fallback. The selected value is passed to Cargo under its canonical `CARGO_REGISTRY_TOKEN` environment variable. Logs identify only the selected secret name, never its value. Tokens are never stored in source files.

Release preparation synchronizes the crate version in both lockfiles without upgrading benchmark dependencies, then runs the full CI matrix for the exact candidate commit. A preparation retry reuses an already pushed bump commit only when its parent and file tree match the candidate. Publishing checks the crate checksum in the registry before creating its matching `vVERSION` tag and GitHub Release with generated notes. To recover a failed publication, rerun the failed jobs so they reuse the prepared commit; dispatch `bump=none` only when the checked-in version is the intended candidate.

## Read further

- [Sampling semantics and complete API map](docs/semantics.md)
- [Platform support and native-interface boundaries](docs/platforms.md)
- [Architecture and evidence](docs/architecture.md)
- [Benchmarks](BENCHMARKS.md)
- [Progress and acceptance record](docs/progress.md)
- [Changelog](CHANGELOG.md)

Licensed under MIT OR Apache-2.0.
