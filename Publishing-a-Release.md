# Overview
Releasing a new version takes one pipeline run and a few manual steps after it. Keep in mind:
1. Native libraries are prebuilt for each of 12 supported architectures and committed to the repository. A release always rebuilds them, so they come from the released sources.
2. The pom version has a `-SNAPSHOT` suffix between releases. The jar and the natives both take their version from `pom.xml`; nothing else holds a version to keep in sync.
3. Release artifacts are built with JDK 11 to ensure maximum compatibility between JREs.
4. Maven Central deployment is handled by maven-release-plugin + central-publishing-maven-plugin. The pipeline only uploads the deployment. A project member with access to the namespace `io.github.java-native` on https://central.sonatype.com publishes it by hand, so nothing is released before it has been verified.
5. [Github Releases](https://github.com/java-native/jssc/releases) get a fat jar built from the tagged revision. It is **not** the same artifact that is sent to Maven Central.
6. The release is staged on a branch `release/v<version>` and reaches `master` only when a maintainer fast-forwards it. Pushes to `master` during the release can't break it.

# Releasing
## 1. Run the pipeline
Trigger [Release New Version](https://github.com/java-native/jssc/actions/workflows/release-new-version.yml) on the branch to release from (normally `master`). The release version defaults to the pom version without `-SNAPSHOT`.

The pipeline:
1. Refuses to start if the tag `v<version>` or the branch `release/v<version>` exists: the version is released already, or an earlier release of it is pending or wasn't cleaned up.
2. Rebuilds the natives on the branch `release/v<version>` with [cross-compile.yml](https://github.com/java-native/jssc/actions/workflows/cross-compile.yml), as a single `Precompiled natives @<rev>` commit on top of the base revision.
3. Verifies the natives: each carries the release version, the base revision and the origin `java-native/jssc` in its `JSSC-IDENT`, no target is missing, and the native sources are unchanged since the revision they were built from.
4. Runs `release:prepare`, which commits the release version (tagged `v<version>`) and the next snapshot, then `release:perform`, which uploads the deployment to the Central Portal. Both work on the runner's clone only.
5. Commits the new version to `README.md`.
6. Pushes the branch and the tag in one atomic push.
7. Creates a draft release on Github Releases with the fat jar.
8. Prints the remaining steps, with the version and branch names filled in, to the summary of the run.

The branch then holds, on top of the base revision: the natives, the tagged release commit, the next snapshot and the README update.

## 2. Verify
* [ ] Login to [Central Portal](https://central.sonatype.com/publishing/deployments) and verify the artifacts are in good shape. This is the time for last minute integration tests:
    * [ ] Are compiled classes at bytecode version 50 (Java 6)?
    * [ ] Is there module-info.class in the package?
    * [ ] Are there no undesired entries in jar manifest file?
    * [ ] Is the artifact compatible with maven projects build with jdk7,8,11...17?
    * [ ] Is the artifact usable on JRE6...17?
    * [ ] Is the artifact usable on all supported OSes?
    * [ ] Do the natives differ from the ones in the previous release? Are glibc symbol versions (Linux) and `minos` (macOS) as expected?
* Check the draft on the [Github Releases](https://github.com/java-native/jssc/releases) page
    * [ ] Verify the release has been created on the correct tagged commit
    * [ ] Verify the sources and javadoc jars are included
    * [ ] Verify jar *with dependencies* is included
    * [ ] Update release notes in the description

## 3. Publish
In this order:
* [ ] Publish the deployment in Central Portal
* [ ] Fast-forward `master` to the release branch:
   ```bash
   git fetch origin
   git push origin origin/release/v<version>:master
   ```
   If `master` has moved since the release started, merge instead. **Never** rebase or squash, which would leave the tag off `master`. That includes the "Rebase and merge" button of a pull request, which rewrites commits even when a fast-forward is possible.
   ```bash
   git checkout master && git pull
   git merge --no-ff origin/release/v<version>
   git push origin master
   ```
   To keep the history linear, announce the release and avoid merging to `master` while it runs.
* [ ] Publish the draft release. This updates the version on the wiki ([[Add Dependency]]).
* [ ] Delete the release branch: `git push origin --delete release/v<version>`. The tag keeps the commits.

## If something goes wrong
Nothing is published until step 3, and a failed run leaves no tag behind. To start over:
* [ ] Drop the deployment in Central Portal, if there is one
* [ ] Delete the draft release, if there is one
* [ ] Delete the branch, and the tag if it was pushed: `git push origin --delete release/v<version> v<version>`
* [ ] Run the pipeline again

A failed run prints these steps to its summary as well.

# Building native libraries manually
### Ubuntu (for Linux and Windows)
* Release binaries are built in [dockcross](https://github.com/dockcross/dockcross) images pinned by `DOCK_CROSS_TAG` in [cross-compile.yml](https://github.com/java-native/jssc/blob/master/.github/workflows/cross-compile.yml), using `mvn -P dockcross` with `-Dos.target.name`, `-Dos.target.arch` and `-Dos.target.bitness`. See [[Compiling]] or [[Cross-Compilation]] for other environments.
* Commit the new `.so` or `.dll` file inside `/src/main/resources-precompiled/natives/linux_64/`, etc.

### MacOS
#### x86_64
These steps are for publishing a 10.9-compatible binary using the 10.9 SDK.  They should work on MacOS 10.9 or higher.
* Install XCode and Command Line Tools
* Install Homebrew
   ```bash
   brew install cmake git maven
   ```
* Install the 10.9 SDKs from XCode 6.2 https://stackoverflow.com/a/10335943/3196753
   * Double-click the DMG, Right-click XCode, Show Package Contents
   * Show Package Contents
   * Copy `Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs` to `/Applications/XCode.app/`
* Compile manually using `cmake`
   ```bash
   cd jssc # if not already
   mkdir build && cd build
   rm -f CMakeCache.txt # clear previous build cache
   cmake .. -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk -DCMAKE_OSX_DEPLOYMENT_TARGET=10.9 -DCMAKE_OSX_ARCHITECTURES=x86_64
   make
   ```
* Commit the new `.dylib` file inside `/src/main/resources-precompiled/natives/osx_64/`

#### aarch64
These steps are for publishing a 11.0-compatible binary using the 11.0 SDK.  They should work on MacOS 11.0 or higher running Apple Silicon
* Install XCode and Command Line Tools
* Install Homebrew
   ```bash
   brew install cmake git maven
   ```
* Install the 11.0 SDKs from XCode 12.2 https://stackoverflow.com/a/10335943/3196753
   * Double-click the DMG, Right-click XCode, Show Package Contents
   * Show Package Contents
   * Copy `Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs` to `/Applications/XCode.app/`
* Compile manually using `cmake`
   ```bash
   cd jssc # if not already
   mkdir build && cd build
   rm -f CMakeCache.txt # clear previous build cache
   cmake .. -DCMAKE_OSX_SYSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.0.sdk -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0 -DCMAKE_OSX_ARCHITECTURES=arm64
   make
   ```
* Commit the new `.dylib` file inside `/src/main/resources-precompiled/natives/osx_arm64/`

