<p align="center">
  <img src="./banner.png" alt="César Marín Banner" width="100%">
</p>

<h3 align="center">Systems Architect · Compilers · Kernel Security</h3>
<p align="center">
  Building deterministic runtimes, compiler-enforced security, and high-throughput data tooling in Rust.<br>
  Senior DevOps / SRE &amp; Cloud Architecture at <a href="https://www.cerberusbyte.com">cerberusbyte.com</a>
</p>

---

### Flagship Projects

| Project | Description | Stack |
|---|---|---|
| **[Helios Lang (`v4.13.1`)](https://github.com/cmarin78/helios-lang)** | Pure-Rust compiled language (`0` C deps) where side effects (`cloud`, `fs`, `net`, `time`, `sys`, `io`, `rand`) live in the type system and compile to Linux `seccomp-BPF` filters. Compile-time SI units, byte-identical parity across interpreter/JIT/Cranelift native binaries, and pure-Rust Vulkan GPU support. | `Rust` · `Cranelift` · `seccomp-BPF` · `Vulkan` |
| **[Nyx](https://github.com/cmarin78/Nyx)** | Post-quantum hardened web browser for Linux `x86_64` featuring per-sandbox navigation isolation ("Boxes"), encrypted cookie vaults, and a CNSA 2.0 password vault. | `Security` · `Linux` |
| **CloudViz** | Multi-tenant, cloud-agnostic infrastructure topology visualization and security auditing platform. | `FastAPI` · `React` · `PostgreSQL` · `Qdrant` · `Prowler` · `Trivy` |

---

### Key Numbers — Helios Lang `v4.13.1`

| Metric | Result | Reference |
|---|---|---|
| `list_growth_100k` | **`0.624 ms`** | Rust `0.725 ms` · Go `1.109 ms` · C `0.569 ms` |
| `gateway_policy_100k` | **`43.46 ms`** | Down from `142.98 ms` (`3.29×`); `~13.9%` behind Rust |
| `Parquet 5M Text E2E` | **`0.26–0.27 s`** · **`4.5 MB` RSS** | Down from `309 MB` (`−98.5%`) |
| Verification | **`9,195` tests** · **`652` parity cases** | Byte-identical across interp / JIT / native (`17/17`) |

---

### Core Stack & Focus

- **Languages & Systems:** `Rust` `Python` `TypeScript` `Cranelift` `seccomp-BPF` `Vulkan` `Linux`
- **Cloud & Infra:** `AWS` `Kubernetes` `Terraform` `Tailscale` `Zero Trust` `Docker`
- **Data & AI:** `PostgreSQL` `Redshift` `Qdrant` `OpenCV` `Local LLM Inference`

---

### Links

[github.com/cmarin78](https://github.com/cmarin78) · [github.com/cmarin78/helios-lang](https://github.com/cmarin78/helios-lang) · [cerberusbyte.com](https://www.cerberusbyte.com)
