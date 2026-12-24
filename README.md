<p align="center">
  <img src="assets/profile-banner.svg" alt="César Marín (@cmarin78)" width="100%">
</p>

<p align="center">
  <a href="https://github.com/cmarin78/helios-lang"><img src="https://img.shields.io/badge/flagship-Helios_Lang_v4.13.1-0f172a?style=flat-square&logo=github" alt="Helios Lang v4.13.1"></a>
  <a href="https://github.com/cmarin78/helios-lang/releases/tag/v4.13.1"><img src="https://img.shields.io/badge/release-Linux_x86__64-2563eb?style=flat-square" alt="Linux x86_64 Release"></a>
  <img src="https://img.shields.io/badge/tests-9%2C195-16a34a?style=flat-square" alt="9,195 tests">
  <img src="https://img.shields.io/badge/C_deps-0-7c3aed?style=flat-square" alt="0 C deps">
</p>

---

### What I Build

I design and build **deterministic systems, compilers, kernel-enforced sandboxes, and high-throughput data engines** — focused on turning engineering invariants into compiler and kernel guarantees rather than documentation promises.

> **Principle:** *Measure first, ship verified artifacts, publish honest limits.*

<p align="center">
  <img src="assets/focus-cards.svg" alt="Engineering focus areas" width="100%">
</p>

---

### Featured Open Release — [Helios Lang (`v4.13.1`)](https://github.com/cmarin78/helios-lang)

A lightweight, deterministic, statically typed systems & simulation language in pure Rust (`0` external C deps) with zero-cost SI units and a 7-effect capability law compiled directly to Linux `seccomp-BPF`.

| Verified Workload | Result (`v4.13.1`) | Context |
|---|---|---|
| **`list_growth_100k`** | **`0.624 ms`** (min `0.524`) | Faster than Rust (`0.725 ms`) and Go (`1.109 ms`); `9.7%` behind C (`0.569 ms`) |
| **`gateway_policy_100k`** | **`43.46 ms`** (`142.98 → 43.46`, **`3.29×`**) | Still `~13.9%` behind Rust (`~38.16 ms`); ahead of Go (`~45.25 ms`) |
| **Parquet 5M Text E2E** | **`0.26–0.27 s`** · **`4.36–4.58 MB` RSS** | Down from `0.58 s` / `309 MB` (**`2.2×` faster, `−98.5%` RAM**) |
| **Parquet 5M Handle E2E** | **`0.20–0.21 s`** (**`25.0M rows/s`**) | `recv_only`: `45.5M rows/s` at `4.4 MB` RSS |
| **`blake3` short keys (32 B)** | **`45.19 ns`** (`−39.6%`) | Constant-time, no `unsafe`, no lookup tables |

- Repo: **[github.com/cmarin78/helios-lang](https://github.com/cmarin78/helios-lang)**
- Sealed binary (`SHA256SUMS.txt`): **[Release `v4.13.1`](https://github.com/cmarin78/helios-lang/releases/tag/v4.13.1)**
- Docs inside repo: `ARCHITECTURE.md` · `docs/getting-started.md` · `docs/benchmarks.md` · `docs/honest-limits.md`

---

### Core Stack

`Rust` · `Cranelift` · `MIR / Compiler Design` · `Linux seccomp-BPF` · `Vulkan / SPIR-V` · `Parquet / Arrow` · `TLS 1.3 / mTLS` · `BLAKE3` · `Go` · `TypeScript` · `Python` · `Linux / Homelab`

---

### Try Helios Lang Offline

```bash
helios --agent          # 10-line machine bootstrap contract (no network)
helios learn --summary  # the whole language in one page
helios doc              # built-in stdlib reference & book
```
