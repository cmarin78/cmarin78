<p align="center">
  <img src="assets/profile-banner.svg" alt="César Marín (@cmarin78)" width="100%">
</p>

<p align="center">
  <img src="assets/focus-cards.svg" alt="Engineering pillars across all public projects" width="100%">
</p>

---

### Who I Am

I'm a **systems architect and independent builder** focused on sovereign, deterministic, self-hosted software — from **compilers, Wayland compositors, and browsers** to **local multi-cloud emulators, zero-trust identity fabrics, and AI reasoning orchestrators**.

> **Principle:** *Measure first, own the critical path, publish honest limits.*

---

### Selected Public Projects

#### Languages, Desktop &amp; Sovereign Systems
| Project | What it is | Stack |
|---|---|---|
| **[helios-lang](https://github.com/cmarin78/helios-lang)** | Deterministic, safe compiled language (`v4.13.1`, `9,195` tests, `652` parity cases, `0` C deps) with compile-time SI units &amp; 7-effect `seccomp-BPF` sandboxing | `Rust` · `Cranelift` · `Vulkan` |
| **[aether](https://github.com/cmarin78/aether)** | Sovereign 60–240 Hz Wayland scrollable &amp; tiling compositor for Arch Linux (sealed `HLSEAL2` releases) | `Wayland` · `Linux` |
| **[Nyx](https://github.com/cmarin78/Nyx)** | Sovereign, post-quantum, zero-bloat web browser for Arch Linux | `Security` · `Linux` |

#### Local Multi-Cloud Emulators (Go)
| Project | What it is | Stack |
|---|---|---|
| **[aws-emulator](https://github.com/cmarin78/aws-emulator)** | Local AWS emulator (S3, SQS, IAM, STS, DynamoDB) | `Go` |
| **[gcp-emulator](https://github.com/cmarin78/gcp-emulator)** | Portable local GCP emulator (IAM, Storage, Compute) with embedded persistence | `Go` |
| **[azure-cloud-emulator](https://github.com/cmarin78/azure-cloud-emulator)** | Local Azure cloud emulator for offline development and testing | `Go` |

#### Zero-Trust Identity, Mesh &amp; Federation
| Project | What it is | Stack |
|---|---|---|
| **[polaris-poc](https://github.com/cmarin78/polaris-poc)** | Corporate identity fabric on OSS: Headscale + Keycloak + MinIO IAM/S3 + Postgres RLS + `kind` + 3 portals | `Python` · `Kubernetes` · `OIDC` |
| **[headscale-poc](https://github.com/cmarin78/headscale-poc)** / **[tailscale-poc](https://github.com/cmarin78/tailscale-poc)** | Tag-based ACLs, MagicDNS, OIDC, and granular access across 8 roles × 10 services | `Headscale` · `Tailscale` · `Python` |
| **[istio-federation](https://github.com/cmarin78/istio-federation)** | Multi-cluster service mesh federation lab | `Istio` · `Shell` |

#### AI Reasoning &amp; Context Orchestration
| Project | What it is | Stack |
|---|---|---|
| **[light-reasoning](https://github.com/cmarin78/light-reasoning)** | Universal Reasoning Graph &amp; Infinite Context Orchestrator | `Python` |

---

### Core Engineering Stack

`Rust` · `Go` · `Python` · `TypeScript` · `C` · `Cranelift` · `Linux / seccomp-BPF` · `Wayland` · `Vulkan / SPIR-V` · `Parquet / Arrow` · `Kubernetes` · `Istio` · `Headscale / Tailscale` · `TLS 1.3 / mTLS` · `BLAKE3`

---

### Latest Flagship Release — [Helios Lang `v4.13.1`](https://github.com/cmarin78/helios-lang/releases/tag/v4.13.1)

- **`list_growth_100k`:** **`0.624 ms`** (faster than Rust `0.725 ms` and Go `1.109 ms`; `9.7%` behind C `0.569 ms`)
- **`gateway_policy_100k`:** `142.98 → 43.46 ms` (**`3.29×` faster**; `~13.9%` behind Rust `~38.16 ms`)
- **Parquet 5M Text E2E:** `0.58 → 0.26–0.27 s` · **`4.36–4.58 MB` RSS** (down from `309 MB`, **`−98.5%`**)
- **`blake3` short keys (32 B):** **`45.19 ns`** (`−39.6%`, constant-time, no `unsafe`)
