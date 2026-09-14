# Configure a Build Run

Manual builds run from the **Build Kernels** workflow
([Actions → Build Kernels → Run workflow](https://github.com/WildKernels/GKI_KernelSU_SUSFS/actions/workflows/main.yml)).
All options below are the dispatch inputs with their defaults.

## Scope

- **Release Type** (`Action` / `Pre-Release` / `Release`, default `Action`)
  `Action` builds and uploads artifacts to the run only — nothing is published.
  `Pre-Release` / `Release` publish a GitHub release under the next `rN` tag
  (`Pre-Release` is flagged as a prerelease).
- **Kernel Version** (default `All`) — limits the build to one kernel line
  (e.g. `6.1.x-android14`). `All` builds every line.
- **Patch date (YYYY-MM), kernel sublevel, lts, or All** (default `All`) —
  narrows within the selected kernel line, e.g. `2025-07` builds just that
  month, `141` just that sublevel, `lts` just the LTS tip.
- **Render release notes preview only** (default off) — renders the notes and
  stops. Skips all builds and any release. Use it to check notes before a
  real run.
- **Kernel Branding** (default `Wild`) — name stamped into the build.

## Sources

- **Commit mode** (`latest` / `verified` / `update`, default `verified`)
  - `latest` resolves every component to its branch tip at run time.
  - `verified` uses the audited pins in `main.yml` for NoMount, the
    KernelSU / ReSukiSU / SukiSU-Ultra roots, and SUSFS
    (KernelSU-Next, KowSU, kernel_patches, AnyKernel3, and DroidSpaces
    always track latest).
  - `update` builds at latest, then promotes the verified pins to what
    just built successfully.

## Root

- **Root Flavor** (default `All`) — `All` builds KernelSU-Next, KernelSU,
  and ReSukiSU. SukiSU-Ultra, KowSU, and No Root are opt-in only.
  KowSU cannot be combined with SUSFS — run it with SUSFS off.
- **SUSFS** (default on) — kernel-level root hiding.
- **NoMount** (default on) — VFS hooks.
- **DroidSpaces** (default on) — chroot/distro support.

## Protections & subsystems

- **Baseband Guard** (default on) — baseband protections.
- **Networking** (default on) — networking stack additions.
- **NTSync** (default on) — NT synchronization primitives.
- **Ptrace Patch** (default on) — ptrace hardening adjustments.
- **Unicode Fix** (default on) — version-specific unicode fixes.
- **BPF Stack** (default on) — BTF + eBPF + FUSE-BPF.
- **Performance** (default off) — extra performance patches. Off by default;
  enable only if you want them.

## Build behavior

- **Use ccache/bazel cache (restore/save)** (default on) — reuses compiler
  caches across runs. Turn off for a fully clean build.
- **Force-load modules with mismatched symbol versions** (default off) —
  patches the module loader's `bad_version` path to accept instead of
  reject, so version-mismatched modules load. Only needed for kernels
  that would otherwise refuse the build.
