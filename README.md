# Hi, I'm César Marín (`@cmarin78`)

Systems architect and builder focused on **compilers, deterministic runtimes, kernel-enforced security, scientific computing, and AI-era infrastructure**.

---

### Flagship Project

- **Helios Lang** (`v4.13.1`, public preview) — a lightweight, deterministic, compiled Swiss Army knife in pure Rust (`0` external C deps) featuring:
  - **7-effect law compiled to Linux `seccomp-BPF`** (`Cloud, Fs, Net, Time, Sys, Io, Rand`) with `TSYNC`, `x32` blocking, and `io_uring` gating.
  - **Zero-cost SI dimensional units** checked at compile time.
  - **Byte-identical parity** across interpreter, JIT, and native Cranelift binaries (`652` parity cases, `9,195` tests).
  - **Pure-Rust dynamic Vulkan compute** (including weighted multi-GPU `matmul_multi_device` across NVIDIA RTX + AMD Radeon).
  - **Hardened stdlib primitives**: `0600 O_NOFOLLOW` exclusive files, key zeroization, native TLS 1.3 / mTLS, constant-time fast `blake3`, and deterministic `prop_*` property testing with shrinking.

### Selected Engineering Highlights (`v4.13.1`)

- **`gateway_policy_100k`:** `142.98 → 43.46 ms` (**`3.29×` faster**, `−69.6%`)
- **Parquet 5M Text E2E:** `0.58 → 0.26–0.27 s` (**`18.5–19.2M rows/s`**) with Max RSS **`309 MB → 4.5 MB` (`−98.5%`)**
- **Parquet 5M Handle E2E:** **`25.0M rows/s`** (`0.20–0.21 s`); `recv_only`: **`45.5M rows/s`** at `4.4 MB` RSS
- **`list_growth_100k`:** **`0.624 ms`** (faster than Rust `0.725 ms` and Go `1.109 ms`)
- **`blake3` short keys (32 B):** **`45.19 ns`** (`−39.6%`, constant-time, no `unsafe`)

### Focus Areas

- Compilers, IRs (MIR/Cranelift), and deterministic execution
- Kernel-level sandboxing (`seccomp-BPF`, `O_NOFOLLOW`, capability-based security)
- Columnar data engines (Parquet/Arrow), numerical simulation & DSP
- Multi-GPU compute (Vulkan/SPIR-V) and agent-safe execution tooling
- Hardware & homelab experimentation (dual GPU, Linux, Raspberry Pi)

### Repositories

- **`cmarin78/helios-lang`** — public preview mirror of Helios Lang (`v4.13.1`)
