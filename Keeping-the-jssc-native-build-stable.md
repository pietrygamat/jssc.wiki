## The problem

The cross-compile workflow stopped working in October 2026. It runs `apt-get install maven openjdk-17-jdk-headless` inside dockcross images pinned to tag `20231208-4e4d3ad`. Those images are Debian bullseye, which reached end of life, so `deb.debian.org` no longer serves its packages and apt returns 404s.

The pin itself is deliberate: newer dockcross images link against newer glibc (#190). Any fix has to respect two constraints:

1. **Maximum backwards compatibility.** The released natives must keep today's glibc, Windows and macOS floors. No silent change to the toolchain, sysroot or SDK is acceptable.
2. **A build that survives time.** Docker image tags, package mirrors and GitHub runner labels all disappear eventually. Upkeep should be rare, deliberate and small.

## What decides compatibility

Only a few inputs reach the released binaries, so only those need freezing:

| Platform | What sets the floor | Where it lives today |
| --- | --- | --- |
| Linux, Windows | Cross compiler and sysroot; CMake | dockcross image, pinned by tag |
| All | `jni.h` / `jni_md.h` | JDK inside the build container |
| macOS | SDK and `MACOSX_DEPLOYMENT_TARGET` | phracker SDK download on a `macos-14` runner |

The Ubuntu runner that hosts Docker does not affect the output. Neither do the Maven and JDK that drive the build, beyond the JNI headers. The JDK and Maven that apt installs never touch the cross compiler, so the archive quick fix leaves the glibc floor unchanged.

## Options compared

The builder image is the only option that removes every runtime dependency on mirrors and runner layout. The output gates are what turn any remaining drift from silent into a failed build.

| Option | Silent changes to natives | Breaks when | Upkeep | Status |
| --- | --- | --- | --- | --- |
| **Quick fix:** point apt at `archive.debian.org` | None; the archive is frozen | archive.debian.org goes away (it has served old releases for decades) | One line | Branch `fix-cross-compilation`; green in [run 38976636511](https://github.com/pietrygamat/jssc/actions/runs/38976636511) |
| **Mount the runner's JDK and Maven** into dockcross | None for the toolchain; the JDK patch level floats (`jni.h` only) | The runner image drops Maven or changes its JDK or cacerts layout (already hit once) | Recurring, on runner changes | [PR #7](https://github.com/pietrygamat/jssc/pull/7) |
| **Builder image:** dockcross base by digest + fixed JDK and Maven, pushed once to GHCR | None; everything is frozen by digest | GHCR goes away | Rebuild only on a deliberate toolchain bump | Proposed here |
| **macOS A:** `macos-15` runners + Xcode SDK + deployment target | Newer SDK; `minos` must be verified | `macos-15-intel` is the last Intel image | Runner bumps | [PR #8](https://github.com/pietrygamat/jssc/pull/8) |
| **macOS B:** osxcross on Linux with the same 10.9 / 11.0 SDKs | None; same SDKs as today | The SDK tarball source goes away | One more toolchain, frozen in the builder image | [PR #9](https://github.com/pietrygamat/jssc/pull/9) |
| **Output gates:** fail on too-new glibc symbols, `minos` or DLL imports | Catches them | Never; it checks the result, not the environment | Raise the floor on purpose | [PR #10](https://github.com/pietrygamat/jssc/pull/10), [#11](https://github.com/pietrygamat/jssc/pull/11), [#12](https://github.com/pietrygamat/jssc/pull/12) |

PR #7 also carries fixes worth keeping whatever we choose: the `build.yml` x86\_64 leg installed `g++-`, which apt reads as "remove g++", so that leg silently built with clang. It also bumps `actions/*` to v5 and stops relying on the image-specific `$XCODE_16_DEVELOPER_DIR`. Its pinning of `ubuntu-24.04` adds upkeep without protecting the natives, because that host only runs Docker.

## Proposal

Once this is in place, routine upkeep is bumping `actions/*` when GitHub deprecates them and rebuilding the builder images when we choose to change toolchains.

1. **Merge the quick fix** (`fix-cross-compilation`). It unblocks releases today and changes nothing in the natives. Optionally add `-o Acquire::Check-Valid-Until=false` in case the archive's release files ever expire.
2. **Take the safe parts of PR #7:** the `g++` fix, `actions/*` v5 and the SDK path out of `$XCODE_16_DEVELOPER_DIR`. Drop the JDK/Maven mount and the runner pins in `cross-compile.yml`.
3. **Introduce builder images.** For each target, a small Dockerfile in the repo:
   - `FROM dockcross/<target>@sha256:<digest>`, the digest of today's `20231208-4e4d3ad`.
   - Add a fixed JDK and Maven from checksum-verified tarballs, or from archive.debian.org at image build time.
   - Push to `ghcr.io/java-native/jssc-build-<target>`, and reference it by digest from `cross-compile.yml`.
   - Rebuild only through a manually triggered workflow. The old digest stays available for rollback.
4. **Make the output gates required for releases** (PRs #10–#12). Record today's floors: highest `GLIBC_x.y` per Linux arch, `minos` per macOS arch, imported DLLs on Windows. A newer value fails the run instead of shipping.
5. **Move macOS release builds into the builder image** with osxcross (PR #9), keeping the 10.9 / 11.0 SDKs and checking their sha256. A macOS runner is then only needed for tests.
6. **Later, if JDK drift ever matters:** vendor `jni.h` and `jni_md.h` from an old JDK. The container would then need no JDK, and Maven could run on the host.

## Open questions

- Are maintainers comfortable hosting builder images under `ghcr.io/java-native`, and who can push to it?
- Which floors do we commit to per platform (for example glibc 2.17 or lower on every Linux arch, macOS 10.9 / 11.0)?
- Is mirroring Apple SDKs anywhere under our control acceptable licence-wise, or do we keep downloading from phracker with a checksum?
- Should `build.yml` (CI only, never released) stay on floating `-latest` runners, so breakage shows up early?

## References

Draft PRs on the [pietrygamat/jssc](https://github.com/pietrygamat/jssc) fork:

- [#7 Pin CI images and stop depending on a stale build environment (B-03)](https://github.com/pietrygamat/jssc/pull/7)
- [#8 Build macOS natives on macos-15 with the Xcode SDK (B-03, direction A)](https://github.com/pietrygamat/jssc/pull/8)
- [#9 Cross-compile macOS natives on Linux with osxcross (B-03, direction B)](https://github.com/pietrygamat/jssc/pull/9)
- [#10 Refuse to release natives that were not rebuilt (B-02)](https://github.com/pietrygamat/jssc/pull/10)
- [#11 Run the static native checks on freshly cross-compiled natives (B-02)](https://github.com/pietrygamat/jssc/pull/11)
- [#12 Check native compatibility limits with readelf/llvm-objdump (B-02)](https://github.com/pietrygamat/jssc/pull/12)

Upstream context: [java-native/jssc#190](https://github.com/java-native/jssc/issues/190) (glibc floor and the dockcross pin).

Background notes on the `agentic` branch: [BACKLOG.md](https://github.com/pietrygamat/jssc/blob/agentic/BACKLOG.md) (items B-02, B-03 and B-12) and [JOURNAL.md](https://github.com/pietrygamat/jssc/blob/agentic/JOURNAL.md).
