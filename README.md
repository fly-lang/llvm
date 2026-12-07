# Fly LLVM toolchains

Prebuilt LLVM **23.1.7** packages for the [Fly](https://github.com/fly-lang/fly) bootstrap:
`libLLVM` (shared), `lld`, `compiler-rt`, `lldb`/`lldb-dap` and the headers, built
with the options Fly needs (no libxml2, no Python, no curses — a package that runs on
any machine of its platform without extra libraries).

The **sources** are upstream LLVM,
[llvm/llvm-project](https://github.com/llvm/llvm-project), at its release tag
`llvmorg-23.1.7`, **unmodified**: Fly needs no patch, only the CMake options in the
workflows. This repository holds only those workflows and the releases they publish.

## Branches

- **`main`** — the workflows for the current LLVM version (`VERSION` in each workflow).
- **`release/<version>`** — the workflows exactly as they built that version's
  releases, kept to rebuild or inspect them.

## Releases

| Release | Asset | Platform | SHA-256 |
|---|---|---|---|
| `v23.1.7-linux-x86_64` | `llvm-23.1.7-x86_64-linux-gnu.tar.gz` | Linux x86_64 | `bbac92d89748342a58e0377f8706c8327c3014f6c62801de0262817ebe0846be` |
| `v23.1.7-win-x64` | `llvm-23.1.7-win-x64.zip` | Windows x64 | `0996c2bcc7ab193862989903fa8e976bd50b4c72296c64600e04c40eb1cd1087` |
| `v23.1.7-macos-aarch64` | `llvm-23.1.7-aarch64-apple-darwin.tar.gz` | macOS arm64 (Apple Silicon), macOS 13+ | `9c28d09d14869e3a08d14ed6d64c0a05f1f172d43bb0eac84780d3e47dd68483` |

The Windows package has no `clang_rt.profile_rocm` (the ROCm/HIP profile runtime of
compiler-rt, which does not compile with MSVC in this version); Fly does not use it.

## Rules

- **A release is written once.** Each package is pinned by SHA-256 downstream; the
  workflows refuse to run when their release already exists. A new build is a new
  version.
- **By hand only.** Every workflow is `workflow_dispatch`:
  `gh workflow run build-macos-arm64.yml -R fly-lang/llvm`.
- The macOS package is checked for dependencies outside the system (Homebrew,
  `/usr/local`) before it is published.
