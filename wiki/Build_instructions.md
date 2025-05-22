---
layout: wiki
---

# Build instructions

This page describes how to build VirtualBox OSE, once you have gotten its source code from our Subversion server, as described on the [Downloads](Downloads) page).

The sources are the same, no matter whether you build on Linux or Windows. But the build instructions differ.

To build, use the `kmk` command after you have entered our development environment. This is the `make` command of [kBuild](kBuild), our homegrown build system. (To avoid confusion with an already installed make program, our make has been renamed to `kmk`). With kBuild, the `BUILD_TYPE` environment variable determines what type is built and can be `release` (enable compiler optimizations, strip debug and profiling code), `debug` (for debugging) or `profile` (for profiling). The default is `release`.

The default build target is `all`, which produces all executables in the `out/{platform}.{architecture}/``{release|profile|debug}/` directories.

If you're looking for code documentation, try `kmk docs` and/or `kmk docs.main`.

 * [Linux host](Linux_build_instructions)

 * [Mac OS X host](Mac_OS_X_build_instructions)

 * [Solaris host](Solaris_build_instructions)

 * [Windows host](Windows_build_instructions)

Host platforms with incomplete support:

 * [FreeBSD host](FreeBSD_build_instructions)

Guest additions only platforms:

 * [OS/2 host](OS2_build_instructions)


