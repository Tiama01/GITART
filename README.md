[![GitArt Status](https://github.com/Tiama01/GITART/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/Tiama01/GITART/actions/workflows/build.yml)

GitArt
==================================

GitArt is a graphical Git client designed to help you understand and manage your source code history. It is maintained by [Tiama01](https://github.com/Tiama01) as a fork of [Gittyup](https://github.com/Murmele/Gittyup) (itself a continuation of [GitAhead](https://github.com/gitahead/gitahead)), with its own visual identity and theming.

Pre-built binaries (macOS `.dmg`, Windows installer, Linux) are produced automatically by the [GitHub Actions workflow](https://github.com/Tiama01/GITART/actions/workflows/build.yml) on every push to `master` — download them from the **Artifacts** section of the latest successful run. See [INSTALL.md](INSTALL.md) for full build-from-source instructions on macOS, Linux and Windows.

![Gittyup](https://raw.githubusercontent.com/Murmele/Gittyup/master/rsrc/screenshots/main_dark_orig.png)
*(screenshot from upstream Gittyup — GitArt's own visual identity is in progress)*

Table of contents
=================
<!--ts-->
   * [Features](#features)
   * [How to Get Help](#how-to-get-help)
   * [Build Environment](#build-environment)
   * [Dependencies](#dependencies)
   * [How to Build](#how-to-build)
   * [How to Install](#how-to-install)
   * [How to Contribute](#how-to-contribute)
   * [License](#license)
<!--te-->

Features
---------------
GitArt inherits all of Gittyup's features (visual commit graph, diff/blame views, branch management, etc.) — see the upstream [GitHub Page](https://murmele.github.io/Gittyup/) for an overview while GitArt's own docs are being written.

How to Get Help
---------------

Report GitArt-specific bugs or feature requests by opening an issue in this
repository's [issue tracker](https://github.com/Tiama01/GITART/issues).

For questions about the underlying engine shared with upstream Gittyup, the
[Stack Overflow `gittyup` tag](http://stackoverflow.com/questions/tagged/gittyup)
and the [Gittyup Matrix channel](https://matrix.to/#/#Gittyup:matrix.org) are
good resources — GitArt doesn't have its own community channels yet.

Build Environment
-----------------

* C++11 compiler
  * Windows - MSVC >= 2017 recommended
  * Linux - GCC >= 6.2 recommended
  * macOS - Xcode >= 10.1 recommended
* CMake >= 3.19
* Ninja (optional)

Dependencies
------------

External dependencies can be satisfied by system libraries or installed
separately. Included dependencies are submodules of this repository. Some
submodules are optional or may also be satisfied by system libraries.

**External Dependencies**

* Qt (required >= 6.4)

**Included Dependencies**

* libgit2 (required)
* cmark (required)
* git (only needed for the credential helpers)
* libssh2 (needed by `libgit2` for SSH support)
* openssl (needed by `libssh2` and `libgit2` on some platforms)

Note that building `OpenSSL` on Windows requires `Perl` and `NASM`.

How to Build
------------

> For a complete, platform-by-platform guide (macOS, Linux, Windows), see [INSTALL.md](INSTALL.md).

**Initialize Submodules**

    git submodule init
    git submodule update --depth 1

**Build OpenSSL**

    # Start from root of gittyup repo.
    cd dep/openssl/openssl

Windows:

    perl Configure VC-WIN64A
    nmake

macOS (Intel):

    ./Configure darwin64-x86_64-cc no-shared
    make
    
macOS (Apple Silicon)

    ./Configure darwin64-arm64-cc no-shared
    make
    
Linux:

    ./config -fPIC
    make

**Configure Build**

    # Start from root of gittyup repo.
    mkdir -p build/release
    cd build/release
    cmake -G Ninja -DCMAKE_BUILD_TYPE=Release ../..

If you have Qt installed in a non-standard location, you may have to
specify the path to Qt by passing `-DCMAKE_PREFIX_PATH=<path-to-qt>`
where `<path-to-qt>` points to the Qt install directory that contains
`bin`, `lib`, etc.

**Build**
```
    ninja
```
    
How to Install
-----------------

GitArt isn't published on Flathub, the AUR or Homebrew under its own name yet.
Until then, the supported way to install it is:

1. Go to [Actions](https://github.com/Tiama01/GITART/actions/workflows/build.yml) and open the latest successful run on `master`.
2. Download the artifact for your platform from the **Artifacts** section at the bottom of the run's summary page (`GitArt macos` for the `.dmg`, `GitArt win64` for the installer).
3. Alternatively, build from source — see [INSTALL.md](INSTALL.md).

How to Contribute
-----------------

We welcome contributions of all kinds, including bug fixes, new features,
documentation and translations. By contributing, you agree to release
your contributions under the terms of the license.

Contribute by following the typical
[GitHub workflow](https://docs.github.com/en/get-started/quickstart/github-flow)
for pull requests. Fork the repository and make changes on a new named
branch. Create pull requests against the `master` branch. Follow the
[seven guidelines](https://chris.beams.io/posts/git-commit/) to writing a
great commit message.

Prior to committing a change, please use `cl-fmt.sh` to ensure your code
adheres to the formatting conventions for this project. You can also use the
`setup-env.sh` script to install a pre-commit hook which will automatically
run `clang-format` against all modified files.

Prior to pushing a change, please ensure you run the unit tests to avoid any
regressions. These are run using `ctest` in `<build-dir>`.

License
-------

GitArt, its upstream Gittyup, and Gittyup's predecessor GitAhead are all licensed under the MIT license. See LICENSE.md for details.
