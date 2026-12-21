# Setup Rattle (unofficial)

A GitHub Action that installs [Rattle](https://github.com/anthropics/rattle)'s compiler on an x86-64 Linux runner, so a workflow can prove and build Rattle programs with upstream's own Bazel rules. Upstream publishes no binaries, and bootstrapping the compiler takes hours; this skips that step. The compiler it installs is byte-identical to the ones at least eight people bootstrapped independently.

**Used by:** at least five public projects build with setup-rattle ([see them](https://github.com/search?q=%22CS21B043%2Fsetup-rattle%40%22+-user%3ACS21B043&type=code)), and the compiler it installs has been downloaded over 1,000 times.

Personal project. Not affiliated with Anthropic. Rattle is a research preview.

It comes from [rattle-bench](https://github.com/CS21B043/rattle-bench), which benchmarks Rattle against C, Rust, Java and Python and builds the compiler that this action installs.

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: CS21B043/setup-rattle@v1
      - run: bazel build --override_module=rattle="$RATTLE_WORKSPACE" //:program
```

For a supply-chain-safe workflow, pin a full commit of this repository instead of `v1`.

Your repository needs a `MODULE.bazel` with `bazel_dep(name = "rattle")`, a `.bazelversion` with `9.3.1`, and a `BUILD.bazel` that uses `rattle_binary` from `@rattle//bazel:rules.bzl`. [`example/`](example) has all three, and [the test workflow](.github/workflows/test.yml) proves, builds and runs it.

## What it does

1. Downloads the compiler for the requested upstream commit from [rattle-bench's release](https://github.com/CS21B043/rattle-bench/releases/tag/rattle-3237c1496), and stops unless the archive and the compiler match SHA-256 hashes written in [`action.yml`](action.yml).
2. Fetches upstream's sources at the same commit, and puts the compiler where upstream's Bazel rules expect it (`rattle/build/rattle`).
3. Adds swap, since proving the standard library can need more memory than a 16 GiB runner has. It keeps 12 GiB of the disk free for the build: if the full swap file doesn't fit, it adds a smaller one, or none, with a warning.
4. Keeps Bazel's results between runs, so the standard library's proofs (about 10 minutes) are checked once rather than every run.

It sets `RATTLE_WORKSPACE` (upstream's Bazel module) and `RATTLE_COMMIT`, and puts `rattle` on the `PATH`.

| Input | Default | |
|---|---|---|
| `commit` | `3237c1496` | The upstream commit. Only the commits listed in `action.yml` are supported. |
| `sources` | `true` | Fetch upstream's sources too. |
| `cache-proofs` | `true` | Keep Bazel's results between runs. |
| `swap-gb` | `16` | Swap to add, in GiB. `0` adds none. |

**Disk space.** A standard GitHub-hosted runner may not have room for the full 16 GiB swap file and the build. To free about 20 GiB first, add this step before the action:

```yaml
- run: sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc
```

## What you are trusting

The compiler is part of what a Rattle proof trusts, and upstream recommends building it yourself. This action trusts a binary instead, so here is what backs it:

- It was bootstrapped from the unchanged upstream sources by a [public workflow run](https://github.com/CS21B043/rattle-bench/actions/runs/50370021049), whose log you can read.
- Its SHA-256, `f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0`, is the one that at least eight independent bootstraps of the same commit, on different machines, have reported publicly:

  | Built by | Machine | Report |
  |---|---|---|
  | Decryptu | not stated | [rattle-prebuilt](https://github.com/Decryptu/rattle-prebuilt/releases/tag/build-3237c1496) |
  | CS21B043 (this action's author) | GitHub-hosted runner, 4 vCPUs, 239 min | [workflow run](https://github.com/CS21B043/rattle-bench/actions/runs/50370021049) |
  | fatihyildizhan | Google Cloud, 96 vCPUs, 81 min | [anthropics/rattle#13](https://github.com/anthropics/rattle/issues/13) |
  | mikamika06 | AMD EPYC 7B13, 64 cores, 3 h 35 min | [anthropics/rattle#13](https://github.com/anthropics/rattle/issues/13), [rattleup](https://github.com/mikamika06/rattleup/releases/tag/rattle-3237c1496) |
  | aarondcarr | Hetzner CPX62, 16 cores, 3 h | [rattle-automata](https://github.com/aarondcarr/rattle-automata#readme) |
  | crutcher | 128 cores, 2 h 8 min | [jattle](https://github.com/crutcher/jattle/blob/main/docs/TOOLCHAIN.md) |
  | mikolalysenko | GitHub Actions, 5 h 37 min | [workflow run](https://github.com/mikolalysenko/ratdis/actions/runs/50413072999) |
  | istraCipri | AMD Ryzen 7 9800X3D, 8 cores, WSL2, 1 h 50 min | [anthropics/rattle#13](https://github.com/anthropics/rattle/issues/13) |
- The action checks that hash itself, so a changed release asset fails the step rather than running.

If that isn't enough for your use, bootstrap the compiler yourself with [rattle-bench's `scripts/build-rattle.sh`](https://github.com/CS21B043/rattle-bench/blob/main/scripts/build-rattle.sh) and compare its hash.


## Contributing

Bootstrap reports, bug reports and improvements are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache-2.0, like Rattle. The compiler's release includes Rattle's license and notices.
