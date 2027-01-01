# Awesome Zig [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="https://ziglang.org/zig-logo-light.svg" align="right" width="100">](https://ziglang.org)

[Zig](<https://en.wikipedia.org/wiki/Zig_(programming_language)>) is a general-purpose programming language and toolchain for maintaining robust, optimal and reusable software.

> [!IMPORTANT]
> Zig is a rapidly evolving language. Some projects listed here may require a specific version of the Zig compiler (e.g., the latest `master` or a stable release like `0.13.0`). Always check the project's repository for compatibility.

[Contributing](contributing.md)

## Contents

<!-- toc -->

- [Fundamentals](#fundamentals)
  - [Learning Resources](#learning-resources)
  - [Community](#community)
  - [Text Editors](#text-editors)
  - [Linters](#linters)
  - [Documentation and Testing](#documentation-and-testing)
  - [Package and Version Manager](#package-and-version-manager)
  - [Utility](#utility)
  - [Linker](#linker)
  - [Performance Benchmark](#performance-benchmark)
- [Language Essentials](#language-essentials)
  - [Memory Allocator and Management](#memory-allocator-and-management)
  - [Data Structure and Algorithm](#data-structure-and-algorithm)
  - [String Processing](#string-processing)
  - [Parser Library](#parser-library)
  - [Logging Processing](#logging-processing)
  - [File Format Processing](#file-format-processing)
  - [Date, Time and Timezones](#date-time-and-timezones)
  - [Command Line and Argument Parser](#command-line-and-argument-parser)
  - [Finite State Machine](#finite-state-machine)
- [Systems Programming](#systems-programming)
  - [Asynchronous Runtime](#asynchronous-runtime)
  - [Multithreading](#multithreading)
  - [Embedded Development](#embedded-development)
  - [Operating Systems](#operating-systems)
  - [Compilers and Interpreters](#compilers-and-interpreters)
  - [Emulators](#emulators)
  - [Kernel and Containers](#kernel-and-containers)
- [Network & Web](#network--web)
  - [Network](#network)
  - [Browser](#browser)
  - [Web Framework](#web-framework)
  - [Web3 Framework](#web3-framework)
  - [WebAssembly](#webassembly)
- [Data & Science](#data--science)
  - [Database](#database)
  - [Linear Algebra](#linear-algebra)
  - [Scientific Computation](#scientific-computation)
  - [Machine Learning Framework](#machine-learning-framework)
  - [Large Language Model](#large-language-model)
  - [Machine Learning](#machine-learning)
  - [Encryption](#encryption)
  - [Sensor and Communication Interface](#sensor-and-communication-interface)
- [Multimedia & Graphics](#multimedia--graphics)
  - [GPU Computing](#gpu-computing)
  - [Graphics Library](#graphics-library)
  - [GUI](#gui)
  - [Game Development](#game-development)
  - [Audio Processing](#audio-processing)
  - [Image and Video Processing](#image-and-video-processing)
- [Interoperability](#interoperability)
  - [FFI Bindings](#ffi-bindings)
  - [Build with Zig](#build-with-zig)
  - [Zig Progress Protocol](#zig-progress-protocol)

<!-- tocstop -->

## Fundamentals

### Learning Resources

- [Zig Language Reference](https://ziglang.org/documentation/master/) - An introduction to the language with examples.
- [Zig In-depth Overview](https://ziglang.org/learn/overview/) - In-depth Overview of the Zig philosophy.
- [Zig Guide](https://zig.guide) - Get started with the Zig programming language.
- [Zig cookbook](https://cookbook.ziglang.cc/) - A collection of simple Zig programs that demonstrate good practices to accomplish common programming tasks.
- [Zig in 30 minutes](https://gist.github.com/ityonemo/769532c2017ed9143f3571e5ac104e50) - A half-hour to learn Zig.
- [Ziglings](https://ziglings.org/) - Learn the Zig programming language by fixing tiny broken programs.
- [Learning Zig](https://www.openmymind.net/learning_zig/) - This guide aims to make you comfortable with Zig. It assumes prior programming experience, though not in any particular language.
- [Zig 圣经](https://course.ziglang.cc/) - Chinese 简单、快速地学习 Zig.
- [Изучаем язык программирования Zig](https://zig-lang.ru/) - Russian textbook and blog about Zig.
- [Introduction to Zig - a project based book](https://pedropark99.github.io/zig-book/) - This is an open book by author `Pedro Duarte Faria` that provides an introduction to the Zig programming language, which is a new general-purpose, and low-level language for building robust and optimal software.
- [Systems Programming with Zig](https://www.manning.com/books/systems-programming-with-zig) - This book teaches how to write quality, useful Zig applications without relying on libraries or frameworks.
- [Zen of Zig](https://zenofzig.com) - Interactive Zig book, teaching from beginner to intermediate level with playgrounds and illustrations. Also available on [Leanpub](https://leanpub.com/zenofzig).

### Community

- [Ziggit](https://ziggit.dev/) - The Zig forum.
- [Discord](https://discord.gg/zig) - Official Zig Discord server.
- [ZigCC](https://ziglang.cc) - Chinese Zig community.
- [Reddit](https://www.reddit.com/r/Zig/) - The Zig subreddit.
- [Zig Monthly](https://zig.news/) - Articles and news from the community.
- [Zigistry/Zigistry](https://github.com/Zigistry/Zigistry) - A place where you can find all the libraries that suit your Zig lang needs.

### Text Editors

- [FalsePattern/ZigBrains](https://codeberg.org/FalsePattern/ZigBrains) - JetBrains IDEs (CLion, IntelliJ IDEA and others) plugin for Zig.
- [jinzhongjia/znvim](https://github.com/jinzhongjia/znvim) - Neovim remote rpc client implementation with Zig.
- [Tetralux/sublime-zig](https://github.com/Tetralux/sublime-zig) - My own, more lightweight, syntax highlighting for the Zig Programming Language.
- [ziglang/sublime-zig-language](https://codeberg.org/ziglang/sublime-zig-language) - Zig language support for Sublime Text.
- [ziglang/vscode-zig](https://codeberg.org/ziglang/vscode-zig) - Zig language support for VSCode.
- [ziglang/zig.vim](https://codeberg.org/ziglang/zig.vim) - Vim configuration for Zig.
- [ziglang/zig-mode](https://codeberg.org/ziglang/zig-mode) - Zig mode for Emacs.
- [zigtools/zls](https://github.com/zigtools/zls) - The @ziglang language server for all your Zig editor tooling needs, from autocomplete to goto-def! [installation](https://zigtools.org/zls/install/).
- [zed-extensions/Zig](https://github.com/zed-extensions/zig) - Zig extension for Zed editor.
- [jinzhongjia/zig-lamp](https://github.com/jinzhongjia/zig-lamp) - Improve the Zig development experience in Neovim.
- [neurocyte/flow](https://github.com/neurocyte/flow) - Flow Control - a programmer's text editor written in Zig.
- [jinzhongjia/zig-analyzer](https://github.com/jinzhongjia/zig-analyzer) - A language server (LSP) for Zig, built on an incremental query engine. AI-generated.

### Linters

- [DonIsaac/zlint](https://github.com/DonIsaac/zlint) - Linter for the Zig programming language.
- [forketyfork/zwanzig](https://github.com/forketyfork/zwanzig) - Static analyzer for Zig with CFG-based checks (leaks, double-free, optional unwrap, stack escapes).
- [KurtWagner/zlinter](https://github.com/KurtWagner/zlinter) - Zig linter that is integrated from source into your `build.zig`.
- [mstdokumaci/zsort](https://github.com/mstdokumaci/zsort) - Import sorter/organizer with pre-commit hook support.

### Documentation and Testing

- [kristoff-it/zig-doctest](https://github.com/kristoff-it/zig-doctest) - A tool for testing snippets of code, useful for websites and books that talk about Zig.
- [ryo-zen/zig-docs-mcp](https://github.com/ryo-zen/zig-docs-mcp) - MCP server providing access to Zig language docs, stdlib references, and working code examples.
- [sb2bg/marionette](https://github.com/sb2bg/marionette) - Deterministic simulation testing for Zig with a `std.Io` implementation, letting you inject faults and replay failures from seeds.
- [newmathphys/kern](https://github.com/newmathphys/kern) - Zero-trust verification gateway: a claim is admitted only with machine evidence, so every Z3 proof DAG is re-checked inside KERN's own Zig kernel and each counterexample is replayed against the real function in Python (for C/Zig/Rust the counterexample comes from the SMT model with machine-type bounds). Contract annotations (`@kern:requires`/`@kern:ensures`) are checked in Python, Zig, C and Rust, and the toolchain ships 147 Lean 4 theorems with 0 `sorry`. AI-assisted.
- [okcontract/zean](https://github.com/okcontract/zean) - Translates supported Zig functions, captured from the compiler's AIR, into executable Lean 4 models so their memory contracts and behavior can be proved in Lean. AI-assisted.

### Package and Version Manager

- [mlugg/setup-zig](https://github.com/mlugg/setup-zig) - Install a Zig compiler for usage in GitHub Actions workflows.
- [asdf-community/asdf-zig](https://github.com/asdf-community/asdf-zig) - Zig plugin for the [asdf](https://github.com/asdf-vm/asdf) version manager.
- [marler8997/zigup](https://github.com/marler8997/zigup) - Download and manage Zig compilers.
- [zigtools/zpm](https://github.com/zigtools/zpm) - Zig package manager helper.
- [jsomedon/night.zig](https://github.com/jsomedon/night.zig) - Simple tool that just install & update Zig nightly.
- [Getzig](https://github.com/matklad/hello-getzig) - An idea for a Zig version manager along the lines of gradle wrapper.
- [mitchellh/zig-overlay](https://github.com/mitchellh/zig-overlay) - Nix flake for the Zig compiler.
- [Cloudef/zig2nix](https://github.com/Cloudef/zig2nix) - Flake for packaging, building and running Zig projects.
- [nix-community/zon2nix](https://github.com/nix-community/zon2nix) - Convert dependencies in build.zig.zon files to Nix expressions.
- [Cloudef/nix-zig-stdenv](https://github.com/Cloudef/nix-zig-stdenv) - Zig based cross-compiling toolchain.
- [joachimschmidt557/zigpkgs](https://github.com/joachimschmidt557/zigpkgs) - A collection of Zig packages built with Nix.
- [lispking/zvm](https://github.com/lispking/zvm) - A fast, dependency-free version manager for Zig written in Zig.
- [nektro/zigmod](https://github.com/nektro/zigmod) - A package manager for the Zig programming language.
- [justrach/nanobrew](https://github.com/justrach/nanobrew) - A fast macOS package manager written in Zig.
- [vezel-dev/zig-sdk](https://github.com/vezel-dev/zig-sdk) - An MSBuild SDK for building Zig, C, and C++ projects using the Zig compiler.
- [tristanisham/zvm](https://github.com/tristanisham/zvm) - Lets you easily install/upgrade between different versions of Zig. ZLS install can be included. (written in Go).
- [rosarp/nu-zigup](https://github.com/rosarp/nu-zigup) - Download & manage Zig compilers & zls binaries. Script is written in nushell.
- [weezy20/zv](https://github.com/weezy20/zv) - Fast Zig/ZLS version manager + project starter kit written in Rust. Binaries available for macOS/Windows/Linux.
- [hendriknielaender/zvm](https://github.com/hendriknielaender/zvm) - A fast and simple Zig version manager written in Zig.
- [indaco/malt](https://github.com/indaco/malt) - Homebrew's whole ecosystem, none of its weight: a single Zig binary with native post_install and a themeable TUI and CLI.

### Utility

- [BrookJeynes/jido](https://github.com/BrookJeynes/jido) - Jido (formerly known as zte) is a small terminal file explorer, written in Zig.
- [fearedbliss/Honeydew](https://codeberg.org/fearedbliss/Honeydew) - A simple snapshot cleaner for OpenZFS written in Zig.
- [fearedbliss/Cantaloupe](https://codeberg.org/fearedbliss/Cantaloupe) - A simple backup replication tool for OpenZFS written in Zig.
- [forketyfork/architect](https://github.com/forketyfork/architect) - A flexible terminal grid for multi-agent AI workflows.
- [Arnau478/hevi](https://github.com/Arnau478/hevi) - A minimalistic and modernized hex viewer, written in Zig.
- [gaskam/workspace](https://github.com/gaskam/workspace) - A powerful Zig-based tool to manage all your GitHub repositories with ease.
- [rockorager.dev/lsr](https://tangled.sh/@rockorager.dev/lsr) - Efficient and fast `ls` alternative, written in Zig.
- [gauravnumber/move.zig](https://github.com/gauravnumber/move.zig) - Zig-based mv with auto conflict resolution.
- [xcaeser/zig-dotenv](https://github.com/xcaeser/zig-dotenv) - A powerful Zig library for loading, parsing, and managing environment variables from .env files.
- [deatil/zig-dotenv](https://github.com/deatil/zig-dotenv) - A parse and set env library for Zig.
- [ktarasov/zigrep](https://github.com/ktarasov/zigrep) - A training project on the implementation of the similarity of the grep utility in Linux in the Zig language.
- [hspak/geteltorito-zig](https://github.com/hspak/geteltorito-zig) - Re-write of geteltorito in Zig.
- [NilsIrl/dockerc](https://github.com/NilsIrl/dockerc) - Container image to single executable compiler.
- [shepherdjerred/macos-cross-compiler](https://github.com/shepherdjerred/macos-cross-compiler) - Cross-compilation toolchain for Zig users to compile binaries for macOS on Linux.
- [rockorager/zzdoc](https://github.com/rockorager/zzdoc) - A scdoc-compatible manpage compiler for use in build.zig.
- [ghostty](https://github.com/ghostty-org/ghostty) - Modern terminal emulator written in Zig.
- [midasdf/zt](https://github.com/midasdf/zt) - Ultra-fast, minimal terminal emulator written in Zig with fbdev, X11, Wayland, and macOS backends.
- [zlist](https://github.com/here-Leslie-Lau/zlist) - A simple, colorful alternative to ls built with Zig.
- [zdu](https://github.com/mjgil-zig/zdu) - A fast, low-memory TUI disk usage analyzer written in Zig.
- [zmx](https://github.com/neurosnap/zmx) - Session persistence for terminal processes.
- [ghext](https://github.com/charlesrocket/ghext) - A small library for extracting head commits from Git repositories.
- [nrdmn/ilo_license_key](https://github.com/nrdmn/ilo_license_key) - This library validates HP iLO license keys.
- [Decryptu/zigdex](https://github.com/Decryptu/zigdex) - Display Pokémon sprites in your terminal. A Zig rewrite of pokeget.
- [mtxr/claude-switch](https://github.com/mtxr/claude-switch) - Switch between Claude Code and Claude Desktop accounts without logging out, with per-directory profiles and concurrent terminals. Standalone binaries for macOS and Linux; Claude Desktop support is macOS only. AI-assisted.
- [copyleftdev/whatthediff](https://github.com/copyleftdev/whatthediff) - Deterministic semantic diff across many files at once — finds consensus, drift, and outliers with inspectable evidence, from configs and JSON/YAML/XML/PDF to executables (SSDeep-style fuzzy analysis). Zero dependencies.
- [bare-devcontainer/templates](https://github.com/bare-devcontainer/templates/tree/main/src/zig) - Security-focused Zig dev container with zls integration and a persistent build cache. The base image is available at [bare-devcontainer/images](https://github.com/bare-devcontainer/images/tree/main/zig).
- [xsawyerx/vind](https://codeberg.org/xsawyerx/vind) - A tiny embeddable full-text search engine that also has a CLI app and a built-in service.
- [Illusionna/LocalTransfer](https://github.com/Illusionna/LocalTransfer) - A fast cross-platform HTTP file server.
- [deatil/zig-rsa](https://github.com/deatil/zig-rsa) - An RSA library for Zig. No-AI.
- [ktarasov/check_links](https://github.com/ktarasov/check_links) - A command-line utility (CLI) written in Zig for checking links on a web page. AI-assisted.
- [lkraider/keywise](https://github.com/lkraider/keywise) - View saved logins from a local Firefox profile. Single binary, TUI and native GUI on macOS and Windows, five OS/arch targets. AI-assisted.
- [hgrsd/duplik](https://codeberg.org/hgrsd/duplik) - Zig-based CLI to detect duplicate files. No-AI.
- [ensky0/tildaz](https://github.com/ensky0/tildaz) - Native Quake-style drop-down terminal for Linux, macOS, and Windows, written in Zig on libghostty-vt. AI-assisted.
- [aikoschurmann/zog](https://github.com/aikoschurmann/zog) - Fast JSONL search engine with a SQL-like query language for filtering, field extraction and aggregation. A SIMD prefilter skips lines that cannot match and a validating parser decides the rest exactly. AI-assisted.
- [BRATAN-CORP/clap](https://github.com/BRATAN-CORP/clap) - Command-line frontend for C/C++ that provisions a pinned, checksum-verified Zig toolchain and supports CMake and Ninja. AI-assisted.
- [im-ng/zf](https://github.com/im-ng/zf) - Neofetch-inspired system info CLI application featuring a modular design for easy tool integration. AI-assisted.
- [im-ng/cronz](https://github.com/im-ng/cronz) - Crontab notation scheduler to repeat one or more Zig functions with pre-allocation. It supports second's level configuration. AI-assisted.
- [im-ng/failsafe.zig](https://github.com/im-ng/failsafe.zig) - Resilience patterns for Zig function executions to make them failsafe as possible, configure directly or through json. AI-assisted.

### Linker

- [kubkon/bold](https://github.com/kubkon/bold) - A drop-in replacement for Apple’s system linker `ld`.

### Performance Benchmark

- [zackradisic/rust-vs-zig](https://github.com/zackradisic/rust-vs-zig) - This is an experiment to evaluate Rust vs. Zig by writing a bytecode interpreter with GC in both languages and comparing them.
- [lucascompython/zigXrustXc](https://github.com/lucascompython/zigXrustXc) - Performance of Zig vs Rust vs C.
- [CoalNova/BasicCompare](https://github.com/CoalNova/BasicCompare) - A basic comparative analysis of C, C++, Rust, and Zig.
- [ziglang/gotta-go-fast](https://github.com/ziglang/gotta-go-fast) - Performance Tracking for Zig.
- [hendriknielaender/zBench](https://github.com/hendriknielaender/zBench) - Simple benchmarking library.
- [andrewrk/poop](https://github.com/andrewrk/poop) - CLI Performance Observer written in Zig.
- [jnordwick/zmida](https://github.com/jnordwick/zmida) - Benchmarking harness for CPU-bound code with adaptive trials, TSC timing, perf counters and text, CSV or gnuplot output. AI-assisted.

## Language Essentials

### Memory Allocator and Management

- [Aandreba/zigrc](https://github.com/Aandreba/zigrc) - Zig reference-counted pointers inspired by Rust's Rc and Arc. [aandreba.github.io/zigrc/](https://aandreba.github.io/zigrc/).
- [DutchGhost/zorrow](https://github.com/DutchGhost/zorrow) - Borrowchecker in Zig. This is a userlevel implementation of borrowchk in Zig.
- [mdsteele/ziegfried](https://github.com/mdsteele/ziegfried) - A general-purpose memory allocator for Zig.
- [fengb/zee_alloc](https://github.com/fengb/zee_alloc) - Tiny Zig allocator primarily targeting WebAssembly.
- [suirad/Seal](https://github.com/suirad/Seal) - An allocator that wraps another allocator and detects if memory is leaked after usage.
- [rvcas/mpool](https://github.com/rvcas/mpool) - A memory pool library written in Zig.
- [nsmryan/zig_sealed_and_compact](https://github.com/nsmryan/zig_sealed_and_compact) - Zig functions for memory management.
- [suirad/adma](https://github.com/suirad/adma) - A general purpose, multithreaded capable slab allocator for Zig.
- [hmusgrave/zcirc](https://github.com/hmusgrave/zcirc) - A dynamic circular buffer allocator for Zig.
- [dweiller/zig-composable-allocators](https://github.com/dweiller/zig-composable-allocators) - Comptime-generic composable allocators.
- [bcrist/Zig-TempAllocator](https://github.com/bcrist/Zig-TempAllocator) - Arena allocator for interactive programs and simulations.
- [rdunnington/zig-stable-array](https://github.com/rdunnington/zig-stable-array) - Address-stable array with a max size that allocates directly from virtual memory.
- [dweiller/zimalloc](https://github.com/dweiller/zimalloc) - A general purpose allocator for Zig, inspired by [mimalloc](https://github.com/microsoft/mimalloc).
- [Hejsil/zig-gc](https://github.com/Hejsil/zig-gc) - A super simple mark-and-sweep garbage collector written in Zig.
- [DutchGhost/maybeuninit](https://github.com/DutchGhost/maybeuninit) - MaybeUninit in Zig.

### Data Structure and Algorithm

- [hello-algo-zig](https://github.com/codingonion/hello-algo-zig) - Zig programming language codes for the famous public project [《Hello, Algorithm》|《 Hello，算法 》](https://github.com/krahets/hello-algo) about data structures and algorithms.
- [TheAlgorithms/Zig](https://github.com/TheAlgorithms/Zig) - Collection of Algorithms implemented in Zig.
- [ramsyana/Zig-Math-Algorithms](https://github.com/ramsyana/Zig-Math-Algorithms) - A collection of math algorithms in Zig—primes, Fibonacci, GCD, Euler's Totient, & more! Perfect for learning Zig & math.
- [alichraghi/zort](https://github.com/alichraghi/zort) - Zort: Sorting algorithms in Zig.
- [Srekel/zig-sparse-set](https://github.com/Srekel/zig-sparse-set) - Sparse sets for Zig, supporting both SOA and AOS style.
- [mitchellh/zig-graph](https://github.com/mitchellh/zig-graph) - Directed graph data structure for Zig.
- [ok-ryoko/multiring.zig](https://github.com/ok-ryoko/multiring.zig) - Singly linked, cyclic and hierarchical abstract data type in Zig.
- [jakubgiesler/VecZig](https://github.com/jakubgiesler/VecZig) - Vector implementation in Zig.
- [JacobCrabill/btree.zig](https://github.com/JacobCrabill/btree.zig) - Behavior Tree library written in Zig.
- [DutchGhost/ArrayVec](https://github.com/DutchGhost/ArrayVec) - A library with an ArrayList-like API, except its a static array.
- [emekoi/deque.zig](https://github.com/emekoi/deque.zig) - A lock free chase-lev deque for Zig.
- [kristoff-it/zig-cuckoofilter](https://github.com/kristoff-it/zig-cuckoofilter) - Production-ready Cuckoo Filters for any C ABI compatible target.
- [BarabasGitHub/LZig4](https://github.com/BarabasGitHub/LZig4) - Implementing lz4 in Zig.
- [marijnfs/zigtimsort](https://github.com/marijnfs/zigtimsort) - TimSort implementation for Zig.
- [Sahnvour/zig-containers](https://github.com/Sahnvour/zig-containers) - A set of containers for Zig.
- [booniepepper/zig-data-structures](https://github.com/booniepepper/zig-data-structures) - Home to some experiments in Zig data structures.
- [deckarep/ziglang-set](https://github.com/deckarep/ziglang-set) - A generic and general purpose Set implementation for the Zig language.
- [yamafaktory/hypergraphz](https://github.com/yamafaktory/hypergraphz) - HypergraphZ - A Hypergraph Implementation in Zig.
- [williamw520/toposort](https://github.com/williamw520/toposort) - Topological sort library that produces topological ordered nodes and dependence-free subsets.
- [BraedonWooding/Lazy-Zig](https://github.com/BraedonWooding/Lazy-Zig) - Linq in Zig.
- [OrlovEvgeny/lo.zig](https://github.com/OrlovEvgeny/lo.zig) - A Lodash-style utility library for Zig with zero hidden allocations and lazy iterator-first design.
- [CogitatorTech/ordered](https://github.com/CogitatorTech/ordered) - A sorted collection library (sorted sets and sorted maps) for Zig.
- [kobolds-io/stdx](https://gitlab.com/kobolds-io/stdx) - Helpful extensions to the Zig standard library.
- [guanchzhou/zig-hilbert](https://github.com/guanchzhou/zig-hilbert) - Fast Hilbert curves, sortable marker keys, and S2 cell ids for Zig 0.17. AI-assisted.
- [guanchzhou/zig-planar](https://github.com/guanchzhou/zig-planar) - Planarity testing with embeddings, Kuratowski certificates, and 4- and 5-coloring of planar graphs. AI-assisted.

### String Processing

- [atman/zg](https://codeberg.org/atman/zg) - Provides Unicode text processing for Zig projects. It works correctly with the Russian language and other languages.
- [shaik-abdul-thouhid/ezi-code](https://github.com/shaik-abdul-thouhid/ezi-code) - A comprehensive Unicode library for Zig covering UTF-8/16/32 encoding, normalization (NFC/NFD/NFKC/NFKD), segmentation (grapheme/word/sentence/line), casing, BiDi, collation (UCA/DUCET), and character properties. No dependencies.
- [JakubSzark/zig-string](https://github.com/JakubSzark/zig-string) - Zig String (A UTF-8 String Library). This library is a UTF-8 compatible string library for the Zig programming language.
- [jecolon/zigstr](https://github.com/jecolon/zigstr) - Zigstr is a UTF-8 string type for Zig programs.
- [ziglibs/string-searching](https://github.com/ziglibs/string-searching) - String(not limited to []const u8)-searching algorithms in Zig.
- [hwu1001/zig-string](https://github.com/hwu1001/zig-string) - A String struct made for Zig.

### Parser Library

- [OrlovEvgeny/zigquery](https://github.com/OrlovEvgeny/zigquery) - Zig HTML parser and CSS selector engine for DOM querying and manipulation.
- [tree-sitter/zig-tree-sitter](https://github.com/tree-sitter/zig-tree-sitter) - Zig bindings to the [Tree-sitter](https://tree-sitter.github.io/zig-tree-sitter/) parsing library.
- [eoan-ermine/zig-strparse](https://github.com/eoan-ermine/zig-strparse) - Generic string parsing library for Zig.

### Logging Processing

- [emekoi/log.zig](https://github.com/emekoi/log.zig) - A thread-safe logging library for Zig.
- [g41797/syslog](https://github.com/g41797/syslog) - A [syslog](https://en.wikipedia.org/wiki/Syslog) RFC5424 client library.
- [chrischtel/nexlog](https://github.com/chrischtel/nexlog) - A modern, feature-rich logging library for Zig with thread-safety, file rotation, and colorized output.
- [sam701/slog](https://github.com/sam701/slog) - A configurable, structured logging package for Zig with support for hierarchical loggers.
- [ross-weir/logex](https://github.com/ross-weir/logex) - A library that enriches `std.log` logging with additional functionality and features.
- [muhammad-fiaz/logly.zig](https://github.com/muhammad-fiaz/logly.zig) - A modern, production-grade, high-performance structured logging library for Zig, built for speed and scalability.

### File Format Processing

- [ziglibs/known-folders](https://github.com/ziglibs/known-folders) - Provides access to well-known folders across several operating systems.
- [tiehuis/zig-regex](https://github.com/tiehuis/zig-regex) - A regex implementation for the Zig programming language.
- [shaik-abdul-thouhid/ezi-gex](https://github.com/shaik-abdul-thouhid/ezi-gex) - Unicode-aware regex engine for Zig with runtime and comptime compilation, full \p{} Unicode property support, named captures, and custom pluggable backends (engines).
- [zoptia/zoptia0regex](https://github.com/zoptia/zoptia0regex) - A regular-expression (regex) library — a faithful, linear-time port of Go's regexp (RE2), proven byte-for-byte identical to Go via ~30k differential tests.
- [xcaeser/glob.zig](https://github.com/xcaeser/glob.zig) - Fast and reliable glob pattern matching in pure Zig.
- [jecolon/ziglyph](https://github.com/jecolon/ziglyph) - Unicode text processing for the Zig programming language.
- [kubkon/zig-yaml](https://github.com/kubkon/zig-yaml) - YAML parser for Zig.
- [ezequielramis/zimdjson](https://github.com/ezequielramis/zimdjson) - Parsing gigabytes of JSON per second. Zig port of simdjson with fundamental features.
- [nektro/zig-json](https://github.com/nektro/zig-json) - A JSON library for inspecting arbitrary values.
- [MahBestBro/regex](https://github.com/MahBestBro/regex) - A single file regex library written in and for Zig.
- [karlseguin/log.zig](https://github.com/karlseguin/log.zig) - A structured logger for Zig.
- [mattyhall/tomlz](https://github.com/mattyhall/tomlz) - A well-tested TOML parsing library for Zig.
- [mitchellh/zig-libxml2](https://github.com/mitchellh/zig-libxml2) - Libxml2 built using Zig build system.
- [sam701/zig-toml](https://github.com/sam701/zig-toml) - Zig TOML (v1.0.0) parser.
- [ziglibs/s2s](https://github.com/ziglibs/s2s) - A Zig binary serialization format.
- [aeronavery/zig-toml](https://github.com/aeronavery/zig-toml) - A TOML parser written in Zig.
- [goto-bus-stop/ziguid](https://github.com/goto-bus-stop/ziguid) - GUID parsing/stringifying with Zig.
- [kivikakk/libpcre.zig](https://github.com/kivikakk/libpcre.zig) - Zig bindings to libpcre.
- [kivikakk/koino](https://github.com/kivikakk/koino) - CommonMark + GFM compatible Markdown parser and renderer.
- [vi/zigmkv](https://github.com/vi/zigmkv) - A (WIP) Matroska/webm (mkv) parser in Zig.
- [winksaville/zig-parse-number](https://github.com/winksaville/zig-parse-number) - Implement ParseNumber which can parse any TypeId.Int or TypeId.Float.
- [demizer/markzig](https://github.com/demizer/markzig) - Pure Zig Markdown Parser.
- [thejoshwolfe/hexdump-zip](https://github.com/thejoshwolfe/hexdump-zip) - Produce an annotated hexdump of a zipfile.
- [javiorfo/prettizy](https://github.com/javiorfo/prettizy) - Zig library to prettify JSON and XML strings.
- [javiorfo/zig-epub](https://github.com/javiorfo/zig-epub) - Minimal Zig library for creating EPUB files.
- [rawC1nnamon/elfy.zig](https://github.com/rawC1nnamon/elfy.zig) - Tiny and fast ELF parsing library for Zig.
- [kobolds-io/gnoll](https://gitlab.com/kobolds-io/gnoll) - Zig application configuration handled well.
- [peymanmortazavi/csv-zero](https://github.com/peymanmortazavi/csv-zero) - Zero allocation, SIMD-accelerated CSV iterator and emitter for Zig.
- [OrlovEvgeny/serde.zig](https://github.com/OrlovEvgeny/serde.zig) - Comptime serialization framework for Zig supporting JSON, MessagePack, TOML, YAML, ZON, and CSV.
- [travisstaloch/protobuf-zig](https://github.com/travisstaloch/protobuf-zig) - A protocol buffers implementation in Zig.
- [Arwalk/zig-protobuf](https://github.com/Arwalk/zig-protobuf) - A protobuf 3 implementation for Zig.
- [mattnite/protobuf](https://github.com/mattnite/protobuf) - A pure-Zig Protocol Buffers library with a standalone .proto parser, build-time code generator, and transport-agnostic RPC stub generation. Supports proto2 and proto3.
- [nDimensional/zig-flatbuffers](https://github.com/nDimensional/zig-flatbuffers) - FlatBuffers codegen for Zig, in Zig.
- [MASS4/MEGA4/KTX2](https://gitlab.com/mass4org/mega4/ktx2) - Engine-independent KTX2 texture reader for Zig, decoding compressed and Basis Universal textures to GPU-ready images.
- [MASS4/MEGA4/GUID](https://gitlab.com/mass4org/mega4/guid) - Standalone GUID/UUID library supporting `RFC 4122` v4 and `RFC 9562` v6 (time-ordered) with optional `serde` integration.
- [npmonster/yayl](https://github.com/npmonster/yayl) - YAML 1.2 parser, editor and emitter for Zig. Byte-faithful round trips keep untouched bytes, comments and layout intact. AI-assisted.
- [pedronaugusto/strand](https://github.com/pedronaugusto/strand) - Typed JSON Lines for Zig: one JSON value per line, read and written for append-only logs, line protocols and event streams. AI-assisted.
- [JacobCrabill/zigdown](https://github.com/JacobCrabill/zigdown) - A Markdown toolset, not CommonMark-compliant by design, that renders to the terminal, HTML and Neovim, formats files and runs in-terminal slide shows. AI-assisted.
- [guanchzhou/zig-pkl](https://github.com/guanchzhou/zig-pkl) - Bindings for Apple Pkl over the Message Passing API, with typed evaluation, custom and external readers, and a Pkl-to-Zig code generator. AI-assisted.
- [h0rv/jsonschema.zig](https://github.com/h0rv/jsonschema.zig) - JSON Schema Draft 2020-12 validation and schema generation from Zig types. AI-assisted.
- [kristoff-it/ziggy](https://github.com/kristoff-it/ziggy) - Data serialization language for expressing clear API messages and config files, with schema validation and conversion to/from JSON, YAML and TOML.

### Date, Time and Timezones

- [scento/zig-date](https://github.com/scento/zig-date) - Time and date for Zig. Zig-date is a date and time library for the Zig, inspired by the popular Rust library [chrono](https://github.com/chronotope/chrono).
- [frmdstryr/zig-datetime](https://github.com/frmdstryr/zig-datetime) - A datetime module for Zig with an API similar to Python's Arrow.
- [nektro/zig-time](https://github.com/nektro/zig-time) - A date and time parsing and formatting library for Zig.
- [travisstaloch/date-zig](https://github.com/travisstaloch/date-zig) - Fast calendar algorithms ported to Zig (Cassio Neri's [EAF](https://github.com/cassioneri/eaf)).
- [leroycep/chrono-zig](https://github.com/leroycep/chrono-zig) - Zig port of the Rust chrono crate.
- [karlseguin/zul](https://github.com/karlseguin/zul) - Some date/time handling functionality among the other functionality.
- [clickingbuttons/datetime](https://github.com/clickingbuttons/datetime) - Generic Date, Time, and DateTime library.
- [leroycep/zig-tzif](https://github.com/leroycep/zig-tzif) - [TZif](https://datatracker.ietf.org/doc/html/rfc8536) parser that also handles POSIX timezone strings.
- [FObersteiner/zdt](https://github.com/FObersteiner/zdt) - Timezoned Datetime in Zig. For learning purposes.
- [rockorager/zeit](https://github.com/rockorager/zeit) - Generic date/time library, including time zone loading and conversion.
- [deatil/zig-time](https://github.com/deatil/zig-time) - A date and time parse and format library for Zig.

### Command Line and Argument Parser

- [Hejsil/zig-clap](https://github.com/Hejsil/zig-clap) - A simple and easy to use command line argument parser library for Zig.
- [MasterQ32/zig-args](https://github.com/MasterQ32/zig-args) - Simple-to-use argument parser with struct-based config.
- [jiacai2050/zigcli](https://github.com/jiacai2050/zigcli) - A toolkit for building command lines programs in Zig.
- [PrajwalCH/yazap](https://github.com/PrajwalCH/yazap) - The ultimate Zig library for seamless command line parsing. Effortlessly handles options, subcommands, and custom arguments with ease. [prajwalch.github.io/yazap](https://prajwalch.github.io/yazap).
- [00JCIV00/cova](https://github.com/00JCIV00/cova) - Commands, Options, Values, Arguments. A simple yet robust cross-platform command line argument parsing library for Zig.
- [BanchouBoo/accord](https://github.com/BanchouBoo/accord) - A simple argument parser for Zig.
- [judofyr/parg](https://github.com/judofyr/parg) - Lightweight argument parser for Zig.
- [sam701/zig-cli](https://github.com/sam701/zig-cli) - A simple package for building command line apps in Zig.
- [GabrieleInvernizzi/zig-prompter](https://github.com/GabrieleInvernizzi/zig-prompter) - A flexible library for building interactive command line prompts.
- [kioz-wang/zargs](https://github.com/kioz-wang/zargs) - Another Comptime-argparse for Zig.
- [xcaeser/zli](https://github.com/xcaeser/zli) - Zig command-line interfaces made easy. A blazing fast CLI framework. Build ergonomic, high-performance command-line tools with Zig.
- [CogitatorTech/chilli](https://github.com/CogitatorTech/chilli) - Chilli 🌶️ is a minimalistic CLI framework for Zig.
- [plutowang/zlap](https://github.com/plutowang/zlap) - A declarative, fluent, and type-safe command-line argument parser for Zig with subcommand support, inspired by Rust's clap.
- [muhammad-fiaz/args.zig](https://github.com/muhammad-fiaz/args.zig) - Fast, powerful, and developer-friendly CLI argument parsing library for Zig.
- [hgrsd/zopt](https://codeberg.org/hgrsd/zopt) - Low-ceremony schemaless command line argument parser for the Zig ecosystem. No-AI.
- [sirkon/dap](https://github.com/sirkon/dap) - Declarative command-line argument parser for Zig with compile-time validation, subcommands, help, shell completions, extensive i18n support and command composition. AI-assisted.

### Finite State Machine

- [cryptocode/zigfsm](https://github.com/cryptocode/zigfsm) - Zigfsm is a [finite state machine](https://en.wikipedia.org/wiki/Finite-state_machine) library for Zig.

## Systems Programming

### Asynchronous Runtime

- [mitchellh/libxev](https://github.com/mitchellh/libxev) - A cross-platform, high-performance event loop that provides abstractions for non-blocking IO, timers, events, and more and works on Linux (io_uring or epoll), macOS (kqueue), and WebAssembly + WASI. Available as both a Zig and C API.
- [kprotty/zap](https://github.com/kprotty/zap) - An asynchronous runtime with a focus on performance and resource efficiency.
- [Thomvanoorschot/backstage](https://github.com/Thomvanoorschot/backstage) - Concurrent Actor framework.
- [floscodes/coroutinez](https://github.com/floscodes/coroutinez) - A small runtime for running tasks using coroutines in Zig.
- [lithdew/pike](https://github.com/lithdew/pike) - Async I/O for Zig.
- [neurocyte/thespian](https://github.com/neurocyte/thespian) - An actor library for Zig, C & C++ applications.

### Multithreading

- [g41797/mailbox](https://github.com/g41797/mailbox) - A convenient inter-thread communication mechanism.

### Embedded Development

- [ZigEmbeddedGroup/microzig](https://github.com/ZigEmbeddedGroup/microzig) - Unified abstraction layer and HAL for several microcontrollers.
- [ZigEmbeddedGroup/stmicro-stm32](https://github.com/ZigEmbeddedGroup/stmicro-stm32) - HAL for stm32 (STMicro) devices.
- [ZigEmbeddedGroup/raspberrypi-rp2040](https://github.com/ZigEmbeddedGroup/raspberrypi-rp2040) - MicroZig Hardware Support Package for Raspberry Pi RP2040.
- [ZigEmbeddedGroup/regz](https://github.com/ZigEmbeddedGroup/regz) - Generate Zig code from ATDF or SVD files for microcontrollers.
- [nmeum/zig-riscv-embedded](https://github.com/nmeum/zig-riscv-embedded) - Experimental Zig-based CoAP node for the HiFive1 RISC-V board.
- [lupyuen/pinephone-nuttx](https://github.com/lupyuen/pinephone-nuttx) - Apache NuttX RTOS for PinePhone. Apache NuttX is a lightweight Real-Time Operating System (RTOS) that runs on PINE64 PinePhone. [lupyuen.github.io/articles/what](https://lupyuen.github.io/articles/what).
- [lupyuen/zig-bl602-nuttx](https://github.com/lupyuen/zig-bl602-nuttx) - Zig on RISC-V BL602 with Apache NuttX RTOS and LoRaWAN.
- [leecannon/zig-sbi](https://github.com/leecannon/zig-sbi) - Zig wrapper around the RISC-V SBI specification.
- [eastonman/zesty-core](https://github.com/eastonman/zesty-core) - A RISC-V OS written in Zig.
- [markfirmware/zig-bare-metal-microbit](https://github.com/markfirmware/zig-bare-metal-microbit) - Bare metal microbit program written in Zig.
- [markfirmware/zig-bare-metal-raspberry-pi](https://github.com/markfirmware/zig-bare-metal-raspberry-pi) - Bare metal raspberry pi program written in Zig.
- [tralamazza/embedded_zig](https://github.com/tralamazza/embedded_zig) - A minimal Zig embedded ARM example (STM32F103 blue pill).
- [yvt/zig-armv8m-test](https://github.com/yvt/zig-armv8m-test) - Example Zig-based app for Armv8-M + TrustZone.
- [hspak/brightnessztl](https://github.com/hspak/brightnessztl) - A CLI to control device backlight.
- [justinbalexander/svd2zig](https://github.com/justinbalexander/svd2zig) - Convert System View Description (svd) files to Zig headers for baremetal development.
- [mqttiotstuff/iotmonitor](https://github.com/mqttiotstuff/iotmonitor) - PainLess, Monitor and State server for iot mqtt devices, and software agents. This daemon permit to maintain the execution of constellations of mqtt devices and associated agents.
- [Elara6331/zig-gpio](https://github.com/Elara6331/zig-gpio) - A Zig library for controlling GPIO lines on Linux systems.
- [ringtailsoftware/zeptolibc](https://github.com/ringtailsoftware/zeptolibc) - Essential libc functions in Zig for freestanding targets.

### Operating Systems

- [ZystemOS/Pluto](https://github.com/ZystemOS/pluto) - An x86 kernel written in Zig.
- [davidgm94/birth](https://github.com/davidgm94/birth) - Rise: an attempt to write a better operating system.
- [iguessthislldo/georgios](https://github.com/iguessthislldo/georgios) - Hobby Operating System.
- [rafaelbreno/zig-os](https://github.com/rafaelbreno/zig-os) - A simple OS written in Zig following Philipp Oppermann's posts [Writing an OS in Rust](https://os.phil-opp.com/).
- [jzck/kernel-zig](https://github.com/jzck/kernel-zig) - Hobby x86 kernel Zig.
- [marlersoft/zigwin32](https://github.com/marlersoft/zigwin32) - A complete autogenerated set of Zig bindings for the Win32 API.
- [a1393323447/zcore-os](https://github.com/a1393323447/zcore-os) - A RISC-V OS written in Zig. rCore-OS translated in Zig language.
- [b0bleet/zvisor](https://github.com/b0bleet/zvisor) - Zvisor is an open-source hypervisor written in the Zig programming language, which provides a modern and efficient approach to systems programming.
- [TalonFloof/zorroOS](https://github.com/TalonFloof/zorroOS) - Hobby operating system written in Zig.
- [CascadeOS/CascadeOS](https://github.com/CascadeOS/CascadeOS) - General purpose operating system targeting standard desktops and laptops.
- [AndreaOrru/zen](https://github.com/AndreaOrru/zen) - Experimental operating system written in Zig.
- [DorianXGH/Lukarnel](https://github.com/DorianXGH/Lukarnel) - A microkernel in Zig with rust microservices.
- [liampwll/zig-efi-os](https://github.com/liampwll/zig-efi-os) - Zig-efi-os.
- [nrdmn/uefi-examples](https://github.com/nrdmn/uefi-examples) - UEFI examples in Zig.
- [nrdmn/uefi-paint](https://github.com/nrdmn/uefi-paint) - UEFI-bootable touch paint app.
- [sjdh02/trOS](https://github.com/sjdh02/trOS) - Tiny aarch64 baremetal OS thingy.
- [ZeeBoppityZagZiggity/ZBZZ.OS](https://github.com/ZeeBoppityZagZiggity/ZBZZ.OS) - An operating system built with RISCV and Zig.
- [pbui-project/pbui-main](https://github.com/pbui-project/pbui-main) - The PBUI (POSIX-compliant BSD/Linux Userland Implementation) project is a free and open source project intended to implement some standard library toolsets in the Zig programming language.
- [momumi/x86-zig](https://github.com/momumi/x86-zig) - Library for assembling x86 in Zig (WIP).
- [javiorfo/zig-syslinfo](https://github.com/javiorfo/zig-syslinfo) - Linux sysinfo Zig library.
- [jacobperron/rclzig](https://github.com/jacobperron/rclzig) - ROS 2 client library in Zig.
- [coderonion/MinimalRoboticsPlatform](https://github.com/coderonion/MinimalRoboticsPlatform) - MRP is a minimal microkernel that supports the most fundamental robotic domains. It's thought for highly integrated robotics development.
- [pedronaugusto/conduit](https://github.com/pedronaugusto/conduit) - Starts child processes and gives them pseudo-terminals, on a pty in their own session with a window size, or on pipes killed and reaped with a deadline. AI-assisted.
- [pedronaugusto/lookout](https://github.com/pedronaugusto/lookout) - A file-system watcher for Zig: one Watcher type over each platform's own notification interface, and a polling backend that needs nothing from the kernel. AI-assisted.
- [NoamRothschild/hypervisor](https://github.com/NoamRothschild/hypervisor) - A type 1 hypervisor for Intel VT-x, written from scratch in Zig, that boots an unmodified Linux kernel to a userspace shell. AI-assisted.

### Compilers and Interpreters

- [Aro](https://github.com/Vexu/arocc) - A C compiler with the goal of providing fast compilation and low memory usage with good diagnostics.
- [buzz](https://github.com/buzz-language/buzz) - A small/lightweight statically typed scripting language.
- [dawk](https://codeberg.org/triallax/dawk) - Reasonably fast POSIX-compliant AWK implementation with good diagnostics.
- [Element 0](https://github.com/Element0Lang/element-0) - A small embeddable Lisp dialect written in Zig.
- [fubark/cyber](https://github.com/fubark/cyber) - Fast and concurrent scripting.
- [Fun](https://github.com/omdxp/fun) - A statically-typed language that transpiles to C, combining safety and performance with C's efficiency.
- [fury](https://github.com/fury-lang/fury) - A gradual, safe systems language.
- [squeek502/zua](https://github.com/squeek502/zua) - An implementation of Lua 5.1 in Zig, for learning purposes.
- [Vexu/bog](https://github.com/Vexu/bog) - Small, strongly typed, embeddable language.
- [zish](https://github.com/rotkonetworks/zish) - An opinionated shell written in Zig.
- [fola](https://github.com/kamalogudah/fola) - A Ruby-like programming language implemented in Zig. AI-assisted.

### Emulators

- [Ronsor/riscv-zig](https://github.com/Ronsor/riscv-zig) - A RISC-V emulator written in Zig.
- [leecannon/zriscv](https://github.com/leecannon/zriscv) - RISC-V emulator in Zig.
- [jtgoen/zig-chip-8](https://github.com/jtgoen/zig-chip-8) - Zig Implementation of a Chip-8 Emulator.
- [paoda/zba](https://github.com/paoda/zba) - Game Boy Advance Emulator. Yes, I'm awful with project names.
- [fengb/fundude](https://github.com/fengb/fundude) - Gameboy emulator: Zig -> WebAssembly.
- [GrooveStomp/chip8-zig](https://github.com/GrooveStomp/chip8-zig) - A CHIP-8 emulator written in Zig.
- [isaachier/gbemu](https://github.com/isaachier/gbemu) - Zig Game Boy emulator.
- [tiehuis/zig-gameboy](https://github.com/tiehuis/zig-gameboy) - A gameboy emulator in Zig.
- [emekoi/c8](https://github.com/emekoi/c8) - Chip 8 emulator in Zig.
- [ringtailsoftware/zig-minirv32](https://github.com/ringtailsoftware/zig-minirv32) - Zig RISC-V emulator with Linux and baremetal examples.
- [omdxp/chip8](https://github.com/omdxp/chip8) - Chip8 Emulator in Zig.
- [Alireza-Sobhdoost/Tishtrya](https://github.com/Alireza-Sobhdoost/Tishtrya) - Virtual FPGA board that runs synthesized VHDL with a screen, buttons and switches, accelerated with Vulkan or CUDA. [tishtrya.org](https://tishtrya.org). AI-assisted.

### Kernel and Containers

- [zbpf](https://github.com/tw4452852/zbpf) - Writing eBPF in Zig.
- [oci-spec-zig](https://github.com/navidys/oci-spec-zig) - OCI (Open Container Initiative) runtime, image and distribution spec in Zig.
- [thorcon](https://github.com/navidys/thorcon) - A linux container runtime written in Zig. AI-assisted.

## Network & Web

### Network

- [Nyarum/zigtgshka](https://github.com/Nyarum/zigtgshka) - Memory-safe, high-performance Telegram Bot API library for Zig with zero-cost abstractions and comprehensive examples.
- [sleep3r/mtproto.zig](https://github.com/sleep3r/mtproto.zig) - High-performance Telegram MTProto proxy written in Zig.
- [Vexu/routez](https://github.com/Vexu/routez) - HTTP server for Zig.
- [Vexu/zuri](https://github.com/Vexu/zuri) - URI parser for Zig.
- [karlseguin/http.zig](https://github.com/karlseguin/http.zig) - An HTTP/1.1 server for Zig.
- [muhammad-fiaz/httpx.zig](https://github.com/muhammad-fiaz/httpx.zig) - Production-ready HTTP/1.x/2/3 client and server runtime for Zig with proxy support, concurrency, and protocol primitives.
- [ducdetronquito/h11](https://github.com/ducdetronquito/h11) - I/O-free HTTP/1.1 implementation inspired by hyper/h11.
- [lun-4/zigdig](https://github.com/lun-4/zigdig) - Naive dns client library in Zig.
- [connectFree/ZigZag](https://github.com/connectFree/ZigZag) - Noise Framework implementation in Zig Language for use in EVER/IP and WireGuard.
- [YUX/floo](https://github.com/YUX/floo) - High-throughput, token-authenticated tunneling built in Zig. Multiplexes TCP and UDP services through a Noise-protected transport with 29+ Gbit/s encrypted throughput.
- [euantorano/ip.zig](https://github.com/euantorano/ip.zig) - A Zig library for working with IP Addresses.
- [lun-4/ziget](https://github.com/lun-4/ziget) - Simple wget in Zig without libc.
- [marler8997/netpunch](https://github.com/marler8997/netpunch) - Punch Protocol.
- [mstroecker/zig-robotstxt](https://github.com/mstroecker/zig-robotstxt) - Lightweight Docker image for serving a disallow robots.txt file using the Zig programming language.
- [remeh/statsd-zig](https://github.com/remeh/statsd-zig) - Basic DogStatsD UDP/UDS server supporting gauges and counters and sending these metrics to Datadog.
- [gernest/url](https://github.com/gernest/url) - This is RFC 3986 compliant url parser for Zig.
- [ringtailsoftware/misshod](https://github.com/ringtailsoftware/misshod) - Experimental minimalist SSH client and server in Zig.
- [g41797/beanstalkz](https://github.com/g41797/beanstalkz) - Thread-safe client library for [beanstalkd](https://pmatseykanets.github.io/beanstalkd-docs/), a queue for background job processing.
- [vascocosta/zircon](https://github.com/vascocosta/zircon) - A simple IRC library written in Zig.
- [tardy-org/zzz](https://github.com/tardy-org/zzz) - A framework for writing performant and reliable networked services in Zig. Supports HTTP and HTTPS.
- [Thomvanoorschot/async_zocket](https://github.com/Thomvanoorschot/async_zocket) - Async WebSocket library for Zig, able to run concurrently on a single thread.
- [Thomvanoorschot/wire](https://github.com/Thomvanoorschot/wire) - Basic TCP Server/Client able to run concurrently on a single thread.
- [cocky-punch/raft](https://github.com/cocky-punch/raft) - Raft consensus algorithm implemented in Zig.
- [rktr1998/zig-wol](https://github.com/rktr1998/zig-wol) - Wake-on-lan CLI written in Zig.
- [williamw520/zigjr](https://github.com/williamw520/zigjr) - A lightweight Zig library for building JSON-RPC 2.0 applications.
- [zat.dev/zat](https://tangled.org/zat.dev/zat) - AT Protocol building blocks for zig.
- [zigcord](https://codeberg.org/lipfang/zigcord) - Typed Discord API for Zig.
- [zquic](https://github.com/ch4r10t33r/zquic) - QUIC transport protocol (RFC 9000/9001/9002) with HTTP/3 and QPACK support, written in pure Zig with zero C dependencies.
- [zigtls](https://github.com/Geun-Oh/zigtls) - Zig-native TLS Implementation library for edge/load-balancer event loops, with BoGo strict, interop, and reliability gates.
- [zora](https://github.com/user529/zora) - Telegram bot server that runs hot-reloadable Lua 5.4 rules, with coroutine-based async I/O, SQLite-backed state, and a durable scheduler. Targets Linux and FreeBSD.
- [zig-nostr/nostr](https://github.com/zig-nostr/nostr) - The Nostr protocol natively in Zig: secp256k1/Schnorr keys, events, relay transport with the outbox model, a local-first LMDB event store, NIP-46 remote signing, and more.
- [guanchzhou/zig-klient](https://github.com/guanchzhou/zig-klient) - Kubernetes client library for Zig. AI-assisted.
- [zig-nostr/deed](https://github.com/zig-nostr/deed) - Fastest and smallest nostr command line, built for AI agents and humans. AI-assisted.
- [guanchzhou/zig-telegram](https://github.com/guanchzhou/zig-telegram) - Telegram Bot API 10.3 client, pure-Zig MTProto 2.0 core, and TDLib bridge for Zig 0.17. AI-assisted.
- [ANODs/blackwall](https://github.com/ANODs/blackwall) - A small, fast VPN client that routes every application its own way. AI-generated.
- [ip2location/ip2location-zig](https://github.com/ip2location/ip2location-zig) - Reader for IP2Location BIN databases, with IPv4 and IPv6 country, region, city, ISP and ASN lookups. AI-assisted.
- [ip2location/ip2proxy-zig](https://github.com/ip2location/ip2proxy-zig) - Reader for IP2Proxy BIN databases that identifies VPN, proxy, Tor and data center addresses. AI-assisted.
- [ip2location/ip2location-io-zig](https://github.com/ip2location/ip2location-io-zig) - Client for the IP2Location.io IP geolocation API, supporting keyless and API key access. AI-assisted.

### Browser

- [lightpanda-io/browser](https://github.com/lightpanda-io/browser) - Headless browser designed for AI and automation.

### Web Framework

- [zigzap/zap](https://github.com/zigzap/zap) - Blazingly fast web backends in Zig.
- [karlseguin/websocket.zig](https://github.com/karlseguin/websocket.zig) - A WebSocket implementation for Zig.
- [jiacai2050/lighting](https://github.com/jiacai2050/lighting) - A High-Performance, Lightweight Web Framework for Zig. AI-assisted.
- [nikneym/ws](https://github.com/nikneym/ws) - WebSocket library for Zig ⚡.
- [weebsocket](https://codeberg.org/lipfang/weebsocket) - WebSocket client for Zig, with minimal allocation and a `std.http`-like API.
- [kivikakk/htmlentities.zig](https://github.com/kivikakk/htmlentities.zig) - HTML entity data for Zig.
- [shritesh/zigfmt-web](https://github.com/shritesh/zigfmt-web) - Zig fmt on the web.
- [leroycep/zig-jwt](https://github.com/leroycep/zig-jwt) - JSON Web Tokens for Zig.
- [zon-dev/zinc](https://github.com/zon-dev/zinc) - Zinc is a web framework written in pure Zig with a focus on high performance, usability, security, and extensibility.
- [cztomsik/tokamak](https://github.com/cztomsik/tokamak) - Web framework that leverages dependency injection for clean, modular application development.
- [jetzig-framework/jetzig](https://github.com/jetzig-framework/jetzig) - Jetzig is a web framework written in Zig.
- [by-nir/aws-lambda-zig](https://github.com/by-nir/aws-lambda-zig) - Super-fast AWS Lambda runtime for Zig.
- [deatil/zig-totp](https://github.com/deatil/zig-totp) - A TOTP(Time-based One-Time Password) library for Zig.
- [deatil/zig-jwt](https://github.com/deatil/zig-jwt) - A JWT(JSON Web Token) library for Zig.
- [kristoff-it/zine](https://github.com/kristoff-it/zine) - Static Site Generator written in Zig.
- [uzyn/passcay](https://github.com/uzyn/passcay) - Secure Passkey authentication (WebAuthn) library for Zig.
- [floscodes/zerve](https://github.com/floscodes/zerve) - A simple framework for writing web services in Zig.
- [deatil/zig-paseto](https://github.com/deatil/zig-paseto) - A PASETO (Platform-Agnostic SEcurity TOkens) library for Zig.
- [ziex-dev/ziex](https://github.com/ziex-dev/ziex) - A full-stack web framework for Zig. [ziex.dev](https://ziex.dev).
- [im-ng/zero](https://github.com/im-ng/zero) - A Zig framework for building web applications and microservices as a single binary without garbage collection, with 30+ integrations included [zerofmk.in](https://zerofmk.in). AI-assisted.
- [GuneshRaj/zigar](https://github.com/GuneshRaj/zigar) - Zigar is a web application framework for Zig that supports ASP / JSP-like template syntax with ASP-style tags.
- [llllOllOOll/spider](https://github.com/llllOllOOll/spider) - A web framework for Zig with a focus on ergonomics and performance.
- [brmassa/liquidz](https://gitlab.com/brmassa/liquidz) - A [Liquid template language](https://shopify.github.io/liquid/) implementation in Zig.
- [h0rv/zchema](https://github.com/h0rv/zchema) - Typed JSON APIs with validation and OpenAPI 3.1 generation, built on std.http.Server. AI-assisted.
- [deatil/zig-vin](https://github.com/deatil/zig-vin) - A template render library like jinja2 for zig. AI-assisted.
- [zoda](https://github.com/kamalogudah/zoda) - A small Zig web toolkit inspired by Roda. AI-assisted.

### Web3 Framework

- [Syndica/sig](https://github.com/Syndica/sig) - A Solana Zig RPC Client implementation.
- [lithdew/rheia](https://github.com/lithdew/rheia) - A Blockchain written in Zig.
- [zen-eth/multiformats-zig](https://github.com/zen-eth/multiformats-zig) - This is the Zig implementation of the multiformats [spec](https://github.com/multiformats/multiformats).
- [zen-eth/zig-libp2p](https://github.com/zen-eth/zig-libp2p) - Zig implementation of [libp2p](https://libp2p.io/), a modular network stack that allows you to build your own peer-to-peer applications.
- [EclesioMeloJunior/libp2p-zig](https://github.com/EclesioMeloJunior/libp2p-zig) - A [libp2p](https://libp2p.io/) written in Zig.
- [Raiden1411/zabi](https://github.com/Raiden1411/zabi) - Zabi aims to add support for interacting with Ethereum or any compatible EVM based chain.
- [StrobeLabs/eth.zig](https://github.com/StrobeLabs/eth.zig) - Pure Zig Ethereum client library. Zero dependencies, comptime-first.
- [ch4r10t33r/zigeth](https://github.com/ch4r10t33r/zigeth) - Zig package to interact with Ethereum (inspired from alloy-rs).
- [gballet/zevem](https://github.com/gballet/zevem/) - Ethereum Virtual Machine written in Zig.
- [cryptuon/zig-evm](https://github.com/cryptuon/zig-evm) - Research prototype of an embeddable EVM, with a single-threaded Block-STM reference executor, experimental parallel schedulers, and a C ABI with Python and Rust bindings. AI-assisted.
- [blockblaz/ssz.zig](https://github.com/blockblaz/ssz.zig) - A Zig implementation of the [SSZ serialization protocol](https://github.com/ethereum/eth2.0-specs/blob/dev/ssz/simple-serialize.md).
- [blockblaz/zeam](https://github.com/blockblaz/zeam) - A [Beam Chain](https://github.com/blockblaz/zeam/blob/main/resources/beam.md) written in Zig.
- [blockblaz/hash-zig](https://github.com/blockblaz/hash-zig) - A pure Zig implementation of hash based signatures inspired from the rust implementation.
- [jsign/verkle-crypto](https://github.com/jsign/verkle-crypto) - Cryptography for Ethereum Verkle Trees.
- [Ultra-Code/recblock](https://github.com/Ultra-Code/recblock) - Blockchain for a record management and money transfer system.
- [keep-starknet-strange/ziggy-starkdust](https://github.com/keep-starknet-strange/ziggy-starkdust) - A Zig implementation of Cairo VM for Cairo, the STARK powered provable language.
- [iskyd/walle](https://github.com/iskyd/walle) - A Bitcoin Wallet written in Zig.
- [ryo-zen/zeicoin](https://github.com/ryo-zen/zeicoin) - A fast and lightweight Layer 1 Blockchain written in Zig.
- [okcontract/oksolc](https://github.com/okcontract/oksolc) - A Solidity compiler written in Zig that targets byte-for-byte compatibility with solc 0.8.36 to 0.8.39 on its supported path, optimized via-IR compilation through Standard JSON. AI-assisted.
- [omerfirmak/zevm](https://github.com/omerfirmak/zevm) - An alpha Ethereum Virtual Machine in Zig that dispatches opcodes with threaded code, usable as a library with a pluggable state backend. AI-assisted.

### WebAssembly

- [zig-wasi](https://github.com/andrewrk/zig-wasi) - Minimal WASI Interpreter.
- [zware](https://github.com/malcolmstill/zware) - Zig WebAssembly Runtime Engine. zware is a library for executing WebAssembly embedded in [Zig](https://ziglang.org/) programs.
- [wazm](https://github.com/fengb/wazm) - WebAssembly Zig Machine.
- [zig-wasm-dom](https://github.com/shritesh/zig-wasm-dom) - Zig + WebAssembly + JS + DOM.
- [mitchellh/zig-js](https://github.com/mitchellh/zig-js) - Access the JS host environment from Zig compiled to WebAssembly.
- [zigwasm/wasm-zig](https://github.com/zigwasm/wasm-zig) - Common WebAssembly runtime binding to C API.
- [zigwasm/wasmtime-zig](https://github.com/zigwasm/wasmtime-zig) - Zig embedding of Wasmtime.
- [sleibrock/zigtoys](https://github.com/sleibrock/zigtoys) - All about Zig + WebAssembly and seeing what we can do. [sleibrock.github.io/zigtoys/](https://sleibrock.github.io/zigtoys/).
- [andrewrk/lua-in-the-browser](https://github.com/andrewrk/lua-in-the-browser) - Using Zig to build lua for webassembly.
- [meheleventyone/zig-wasm-test](https://github.com/meheleventyone/zig-wasm-test) - A minimal WebAssembly example using Zig's build system.
- [oltdaniel/zig-js-interplay](https://github.com/oltdaniel/zig-js-interplay) - Seamless integration of Zig and JavaScript in WebAssembly.
- [ringtailsoftware/zig-wasm-audio-framebuffer](https://github.com/ringtailsoftware/zig-wasm-audio-framebuffer) - Examples of integrating Zig and WebAssembly (and C) for audio and graphics on the web (including DOOM).
- [zwasm](https://github.com/zwasm/zwasm) - From-scratch WebAssembly runtime in Zig. Full WebAssembly 3.0 with 100% spec conformance, WASI 0.1/0.2/0.3, and interpreter + JIT (arm64/x86_64) + AOT backends.

## Data & Science

### Database

- [Axion](https://github.com/YUX/axion) - High-Performance, Embeddable Storage Engine for Zig & SQLite.
- [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle) - The distributed financial accounting database designed for mission critical safety and performance. [tigerbeetle.com](https://tigerbeetle.com/).
- [vrischmann/zig-sqlite](https://github.com/vrischmann/zig-sqlite) - Zig-SQLite is a small wrapper around SQLite's C API, making it easier to use with Zig.
- [leroycep/sqlite-zig](https://github.com/leroycep/sqlite-zig) - This repository has Zig bindings for SQLite. It tries to make the SQLite c API more Ziggish.
- [nDimensional/zig-sqlite](https://github.com/nDimensional/zig-sqlite) - Simple, low-level, explicitly-typed SQLite bindings for Zig.
- [mjoerussell/zdb](https://github.com/mjoerussell/zdb) - A library for interacting with databases in Zig.
- [kristoff-it/redis-cuckoofilter](https://github.com/kristoff-it/redis-cuckoofilter) - Hashing-function agnostic Cuckoo filters for Redis.
- [kristoff-it/zig-okredis](https://github.com/kristoff-it/zig-okredis) - Zero-allocation Client for Redis 6+.
- [vrischmann/zig-cassandra](https://github.com/vrischmann/zig-cassandra) - Client for Cassandra 2.1+.
- [speed2exe/myzql](https://github.com/speed2exe/myzql) - MySQL and MariaDB driver in native Zig.
- [karlseguin/pg.zig](https://github.com/karlseguin/pg.zig) - Native PostgreSQL driver / client for Zig.
- [karlseguin/zuckdb.zig](https://github.com/karlseguin/zuckdb.zig) - A DuckDB driver for Zig.
- [thanos/couchbase-zig-client](https://github.com/thanos/couchbase-zig-client) - A wrapper around Couchbase's c library libcoucbase.
- [mailmug/zentropy](https://github.com/mailmug/zentropy) - High-performance, lightweight key-value store (Redis alternative).
- [seqor/seqor](https://github.com/seqor/seqor) - Seqor is a cost-effective, Loki compatible database for logs.
- [zeno-core/zeno](https://github.com/zeno-core/zeno) - High-performance embedded key-value storage engine with ART index, WAL, and sharded concurrency.
- [lispking/kvdb](https://github.com/lispking/kvdb) - A lightweight, high-performance embedded key-value database written in Zig.
- [pedronaugusto/chronicle](https://github.com/pedronaugusto/chronicle) - An append-only event log for Zig, where a journal is a directory of segment files holding one JSON object per line. AI-assisted.
- [antflydb/antfly](https://github.com/antflydb/antfly) - A search-and-inference database written in Zig, with full-text, vector and graph indexes over the same table. AI-assisted.
- [im-ng/cassandra.zig](https://github.com/im-ng/cassandra.zig) - A minimal Cassandra (CQL) client module written in Zig. AI-assisted.
- [im-ng/mongodb.zig](https://github.com/im-ng/mongodb.zig) - A minimal and native MongoDB driver for Zig. AI-assisted.
- [im-ng/mysql.zig](https://github.com/im-ng/mysql.zig) - A minimal and native MySQL driver for Zig. AI-assisted.
- [companyjupiter/zig-orm](https://github.com/companyjupiter/zig-orm) - ORM with compile-time SQL generation and typed query results for SQLite, PostgreSQL, MySQL and MariaDB. AI-generated.

### Linear Algebra

- [kooparse/zalgebra](https://github.com/kooparse/zalgebra) - Linear algebra library for games and real-time graphics.
- [ziglibs/zlm](https://github.com/ziglibs/zlm) - Zig linear mathematics.
- [omaraaa/VecFns](https://github.com/omaraaa/VecFns) - Automatic Vector Math Functions In Zig.
- [Laremere/alg](https://github.com/Laremere/alg) - Algebra for Zig.
- [BanchouBoo/algae](https://github.com/BanchouBoo/algae) - Zig math library focused on game development.
- [JungerBoyo/zmath](https://github.com/JungerBoyo/zmath) - Simple linear algebra library written in Zig.
- [pblischak/zprob](https://github.com/pblischak/zprob) - A Zig Library for Probability Distributions.
- [MASS4/MEGA4/Math-3D](https://gitlab.com/mass4org/mega4/math-3d) - Multi-precision 3D math library (f16/f32/f64) with vectors, matrices, quaternions, rays, and 2D collision primitives.

### Scientific Computation

- [attron/astroz](https://github.com/ATTron/astroz) - Spacecraft and Astronomical Toolkit.

### Machine Learning Framework

- [ggml-zig](https://github.com/codingonion/ggml-zig) - A replacement for [ggml: Tensor library for machine learning](https://github.com/ggerganov/ggml) written in Zig.
- [candrewlee14/zgml](https://github.com/candrewlee14/zgml) - Tensor library for machine learning, inspired by ggml.
- [maihd/zten](https://github.com/maihd/zten) - Tensor library for Zig, based on ggml.
- [andrewCodeDev/ZEIN](https://github.com/andrewCodeDev/ZEIN) - Zig-based implementation of tensors.
- [recursiveGecko/onnxruntime.zig](https://github.com/recursiveGecko/onnxruntime.zig) - Experimental Zig wrapper for ONNX Runtime with examples (Silero VAD, NSNet2).
- [zml](https://github.com/zml/zml) - A high performance machine learning stack for Zig.
- [Zigrad](https://github.com/Marco-Christiani/zigrad) - A deep learning framework built on an autograd engine with high level abstractions and low level control. Trains neural networks 2.5x faster than PyTorch on Apple Silicon and 1.5x faster on CPU.
- [SilasMarvin/dnns-from-scratch-in-zig](https://github.com/SilasMarvin/dnns-from-scratch-in-zig) - A very simple implementation of deep neural networks written in the Zig programming language.
- [myzonerocks/gosslens](https://github.com/myzonerocks/gosslens) - Real-time visual plumbing for agents, with a from-scratch ONNX engine that runs published models on device. AI-assisted.

### Large Language Model

- [cgbur/LLaMa2.zig](https://github.com/cgbur/llama2.zig) - Inference LLaMA 2 in one file of pure Zig.
- [clebert/LLaMa2.zig](https://github.com/clebert/llama2.zig) - Inference LLaMA 2 in pure Zig.
- [CogitatorTech/zigformer](https://github.com/CogitatorTech/zigformer) - ZigFormer is a transformer-based LLM implemented in pure Zig.
- [cognisoc/zigllm](https://github.com/cognisoc/zigllm) - Educational: build an LLM in Zig from scratch — tensors to text generation.
- [cztomsik/clown-code](https://codeberg.org/cztomsik/clown-code) - AI Coding assistant.
- [ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve) - Native LLM inference server for Apple Silicon (MLX + GGUF) with OpenAI- and Anthropic-compatible APIs; ships MLX Core, a macOS menu-bar app. MIT.
- [EugenHotaj/zig_gpt2](https://github.com/EugenHotaj/zig_gpt2) - Neural Network Inference Engine in Zig. GPT2 inference engine written in Zig. The inference engine can run [NanoGPT](https://github.com/karpathy/nanoGPT).
- [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) - Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig.
- [ollama-zig](https://github.com/dravenk/ollama-zig) - Ollama Zig library.
- [renerocksai/gpt4all.zig](https://github.com/renerocksai/gpt4all.zig) - Zig build for a terminal-based chat client for an assistant-style large language model with ~800k GPT-3.5-Turbo Generations based on LLaMA.
- [SMC17/faiss-zig](https://github.com/SMC17/faiss-zig) - Pure-Zig vector similarity search; Flat + HNSW + IVFFlat + IVFPQ. AGPL-3.0.
- [SMC17/safetensors-zig](https://github.com/SMC17/safetensors-zig) - Pure-Zig Hugging Face safetensors reader; ~5x faster than the Rust upstream on Llama-shape parse fixtures. AGPL-3.0.
- [SMC17/tokenizers-zig](https://github.com/SMC17/tokenizers-zig) - Pure-Zig Hugging Face tokenizers covering BPE / WordPiece / Unigram with full HF Encoding parity, sub-token offsets, and a 600-iter property fuzz. AGPL-3.0.
- [SMC17/vllm-zig](https://github.com/SMC17/vllm-zig) - LLM serving substrate. Real TinyLlama forward pass through Zig kernels: RoPE + GQA + KV cache + multi-thread SIMD matmul + streaming. AGPL-3.0.
- [guanchzhou/zig-select](https://github.com/guanchzhou/zig-select) - Budgeted selection of retrieved chunks for LLM context: knapsack packing, score calibration, and diversity. AI-assisted.
- [guanchzhou/zig-diffuse](https://github.com/guanchzhou/zig-diffuse) - Re-ranking of retrieval scores by diffusion on link and nearest-neighbor graphs. AI-assisted.
- [guanchzhou/zig-lsh](https://github.com/guanchzhou/zig-lsh) - Cross-polytope and hyperplane LSH with multi-probe for approximate nearest-neighbor search. AI-assisted.
- [guanchzhou/zig-rabitq](https://github.com/guanchzhou/zig-rabitq) - RaBitQ one- to eight-bit vector codes with error bounds for approximate nearest-neighbor search. AI-assisted.
- [guanchzhou/zig-pq](https://github.com/guanchzhou/zig-pq) - Product quantization, k-means, and IVF-PQ for approximate nearest-neighbor search. AI-assisted.
- [h0rv/instructor.zig](https://github.com/h0rv/instructor.zig) - Structured LLM output with validation and retries for OpenAI and Anthropic. AI-assisted.
- [h0rv/openai.zig](https://github.com/h0rv/openai.zig) - Generated SDK for the OpenAI API. AI-assisted.
- [h0rv/anthropic.zig](https://github.com/h0rv/anthropic.zig) - Generated SDK for the Anthropic API. AI-assisted.
- [h0rv/openresponses.zig](https://github.com/h0rv/openresponses.zig) - Generated SDK for the Open Responses API specification. AI-assisted.
- [efesozen/codebale](https://github.com/efesozen/codebale) - Pack a codebase into one prompt-ready file for LLMs, following nested `.gitignore` rules, redacting well-known API key formats and fitting a calibrated token budget. Single binary, no dependencies. AI-generated.
- [syuchua/zpi](https://github.com/syuchua/zpi) - Native Zig 0.17 terminal coding agent with default OS sandboxing (Seatbelt/Landlock), pure-Zig BM25 Context Mode, Code Mode, and zero-Node pure-Zig plugins. MIT. AI-assisted.
- [chy3xyz/zaif](https://github.com/chy3xyz/zaif) - A terminal-native personal AI agent: one static Zig binary, persistent persona and memory, an MCP bridge, hooks, and an optional sandbox. AI-assisted.

### Machine Learning

- [zerotech-studio/zack](https://github.com/zerotech-studio/zack) - Backtesting engine for trading strategies, written in Zig.
- [Thomvanoorschot/zigma](https://github.com/Thomvanoorschot/zigma) - Algorithmic trading framework leveraging Actor based concurrency and a WebAssembly client.

### Encryption

- [gernest/base32](https://github.com/gernest/base32) - Base32 encoding/decoding for Ziglang.
- [deatil/zpem](https://github.com/deatil/zpem) - A pem parse and encode library for Zig.
- [deatil/zig-md2](https://github.com/deatil/zig-md2) - A MD2 hash function library for Zig.
- [deatil/zig-md4](https://github.com/deatil/zig-md4) - A MD4 hash function library for Zig.
- [deatil/zig-sm3](https://github.com/deatil/zig-sm3) - A SM3 hash function library for Zig.
- [myzonerocks/gossveil](https://github.com/myzonerocks/gossveil) - End-to-end encryption library for messaging applications, written in Zig. No-AI.
- [Defense-Exploration-Holdings/crypto-api-ng](https://github.com/Defense-Exploration-Holdings/crypto-api-ng) - Zero-dependency hashing library (MD/SHA/SHA-3/BLAKE/RIPEMD/Whirlpool/Streebog/SM3, HMAC, PBKDF2, HKDF) in Zig, shipped to npm as WebAssembly. AI-generated.

### Sensor and Communication Interface

- [MasterQ32/zig-network](https://github.com/MasterQ32/zig-network) - A smallest-common-subset of socket functions for crossplatform networking, TCP & UDP.
- [ZigEmbeddedGroup/serial](https://github.com/ZigEmbeddedGroup/serial) - Serial port configuration library for Zig.
- [tetsu-koba/v4l2capture](https://github.com/tetsu-koba/v4l2capture) - v4l2 video capturer written in Zig.
- [kdchambers/reel](https://github.com/kdchambers/reel) - Screen capture software for Linux / Wayland.
- [ringtailsoftware/commy](https://github.com/ringtailsoftware/commy) - Serial terminal monitor for Linux, Mac and Windows.

## Multimedia & Graphics

### GPU Computing

- [gwenzek/cudaz](https://github.com/gwenzek/cudaz) - Toy Cuda wrapper for Zig.
- [lennyerik/cutransform](https://github.com/lennyerik/cutransform) - CUDA kernels in any language supported by LLVM.
- [Snektron/vulkan-zig](https://github.com/Snektron/vulkan-zig) - Vulkan binding generator for Zig.
- [hexops/mach-gpu](https://github.com/hexops/mach-gpu) - Provides a truly cross-platform graphics API for Zig (desktop, mobile, and web) with unified low-level graphics & compute backed by Vulkan, Metal, D3D12, and OpenGL (as a best-effort fallback).
- [hexops/mach-gpu-dawn](https://github.com/hexops/mach-gpu-dawn) - Google's Dawn WebGPU implementation, cross-compiled with Zig into a single static library.
- [ckrowland/simulations](https://github.com/ckrowland/simulations) - GPU accelerated visual simulations.
- [Avokadoen/zig_vulkan](https://github.com/Avokadoen/zig_vulkan) - Voxel ray tracing using Vulkan compute.
- [akhildevelops/cudaz](https://github.com/akhildevelops/cudaz) - Cuda wrapper for interacting with GPUs in Zig.
- [e253/zig-ocl](https://github.com/e253/zig-ocl) - Static Zig Build of the OpenCL ICD Loader from Khronos Group.
- [MASS4/MEGA4/GPU](https://gitlab.com/mass4org/mega4/gpu) - Minimal window + GPU device platform layer for Zig built on `SDL3`'s GPU API (`Vulkan`/`Metal`/`D3D12`).

### Graphics Library

- [ziglibs/zgl](https://github.com/ziglibs/zgl) - Zig OpenGL Wrapper.
- [MasterQ32/SDL.zig](https://github.com/MasterQ32/SDL.zig) - A shallow wrapper around SDL that provides object API and error handling.
- [andrewrk/SDL](https://github.com/andrewrk/SDL) - SDL with the build system replaced by Zig. [libsdl.org](https://libsdl.org/).
- [MasterQ32/Zig-OpenGL](https://github.com/MasterQ32/zig-opengl) - OpenGL binding generator based on the OpenGL registry.
- [MasterQ32/zero-graphics](https://github.com/MasterQ32/zero-graphics) - Application framework based on OpenGL ES 2.0. Runs on desktop machines, Android phones and the web.
- [JonSnowbd/ZT](https://github.com/JonSnowbd/ZT) - A Zig based Imgui Application framework.
- [craftlinks/zig_learn_opengl](https://github.com/craftlinks/zig_learn_opengl) - Follow the Learn-OpenGL book using Zig.
- [ashpil/moonshine](https://github.com/ashpil/moonshine) - A general purpose ray traced renderer built with Zig + Vulkan.
- [fabioarnold/nanovg-zig](https://github.com/fabioarnold/nanovg-zig) - [NanoVG](https://github.com/memononen/nanovg) - Zig Version. A small anti-aliased hardware-accelerated vector graphics library. [fabioarnold.github.io/nanovg-zig/](https://fabioarnold.github.io/nanovg-zig/).
- [fubark/cosmic](https://github.com/fubark/cosmic) - A platform for computing and creating applications. [cosmic.ooo](https://www.cosmic.ooo/).
- [renerocksai/slides](https://github.com/renerocksai/slides) - This project is both a case study and also marks my first steps in the programming language Zig, towards creating a simple but powerful [imgui](https://github.com/ocornut/imgui/wiki#about-the-imgui-paradigm) based, OpenGL-rendered slideshow app in Zig.
- [TinyVG/sdk](https://github.com/TinyVG/sdk) - TinyVG software development kit. [tinyvg.tech/](https://tinyvg.tech/).
- [andrewrk/zig-vulkan-triangle](https://github.com/andrewrk/zig-vulkan-triangle) - Simple triangle displayed using Vulkan, glfw, and Zig.
- [cshenton/learnopengl](https://github.com/cshenton/learnopengl) - Zig Learn OpenGL.
- [river](https://codeberg.org/river/river) - A dynamic tiling Wayland compositor.
- [Nelarius/weekend-raytracer-zig](https://github.com/Nelarius/weekend-raytracer-zig) - A Zig implementation of the "Ray Tracing in One Weekend" book.
- [SpexGuy/Zig-Gltf-Display](https://github.com/SpexGuy/Zig-Gltf-Display) - A program that displays glTF files using Vulkan, written in Zig.
- [tiehuis/zig-raytrace](https://github.com/tiehuis/zig-raytrace) - Simple raytracer in Zig.
- [tiehuis/zig-sdl2](https://github.com/tiehuis/zig-sdl2) - SDL2 bindings for Zig.
- [winksaville/zig-3d-soft-engine](https://github.com/winksaville/zig-3d-soft-engine) - An attempt to create a 3D engine in software using Zig.
- [Thomvanoorschot/zignite](https://github.com/Thomvanoorschot/zignite) - Simple cross platform rendering engine able to compile to WebAssembly with WebWorkers support.
- [rockorager/libvaxis](https://github.com/rockorager/libvaxis) - Modern TUI library written in Zig.
- [zig-plotille](https://github.com/tammoippen/zig-plotille) - Terminal plotting library using Unicode braille characters.
- [xtxf](https://github.com/charlesrocket/xtxf) - The Matrix screensaver in Zig.
- [zsdl3](https://github.com/felixuxx/zsdl3) - SDL3 bindings for Zig.
- [anomalyco/opentui](https://github.com/anomalyco/opentui) - A library for building terminal user interfaces.
- [vancluever/z2d](https://github.com/vancluever/z2d) - A pure Zig 2D graphics library.
- [pedronaugusto/morse](https://github.com/pedronaugusto/morse) - Writes terminal control sequences and parses the bytes a terminal sends back: keys, mouse reports, and the replies to questions a program asks. AI-assisted.

### GUI

- [Capy](https://github.com/capy-ui/capy) - Build one codebase and get native UI on Windows, Linux and Web. [capy-ui.org](https://capy-ui.org/).
- [david-vanderson/dvui](https://github.com/david-vanderson/dvui) - Easy to Integrate Immediate Mode GUI for Zig.
- [kassane/qml_zig](https://github.com/kassane/qml_zig) - QML bindings for the Zig programming language.
- [rcalixte/libqt6zig](https://github.com/rcalixte/libqt6zig) - Qt 6 for Zig.
- [MoAlyousef/zfltk](https://github.com/MoAlyousef/zfltk) - Zig bindings for the FLTK gui library.
- [Aransentin/ZWL](https://github.com/Aransentin/ZWL) - A Zig Windowing Library.
- [batiati/IUPforZig](https://github.com/batiati/IUPforZig) - IUP (Portable User Interface Toolkit) bindings for the Zig language.
- [donpdonp/zootdeck](https://github.com/donpdonp/zootdeck) - Fediverse GTK Desktop Reader. [donpdonp.github.io/zootdeck/](https://donpdonp.github.io/zootdeck/).
- [lupyuen/zig-lvgl-nuttx](https://github.com/lupyuen/zig-lvgl-nuttx) - Zig LVGL Touchscreen App on Apache NuttX RTOS.
- [lupyuen/pinephone-lvgl-zig](https://github.com/lupyuen/pinephone-lvgl-zig) - LVGL for PinePhone (and WebAssembly) with Zig and Apache NuttX RTOS. [lupyuen.github.io/articles/lvgl2](https://lupyuen.github.io/articles/lvgl2).
- [ziglibs/positron](https://github.com/ziglibs/positron) - A web renderer frontend for Zig applications.
- [webui-dev/zig-webui](https://github.com/webui-dev/zig-webui) - Use any web browser or WebView as GUI, with your preferred language in the backend and HTML5 in the frontend, all in a lightweight portable lib.
- [star-tek-mb/zig-tray](https://github.com/star-tek-mb/zig-tray) - Create tray applications with Zig.
- [kotsutsumi/zylix](https://github.com/kotsutsumi/zylix) - Zig powered cross-platform UI framework with Virtual DOM.
- [meszmate/zigzag](https://github.com/meszmate/zigzag) - The TUI Framework for Zig.
- [happystraw/zig-webview](https://github.com/happystraw/zig-webview) - Zig bindings for webview/webview, a tiny cross-platform library for building desktop applications with web technologies using a native browser widget.
- [pparaxan/quark](https://codeberg.org/pparaxan/quark) - Vulkan-based GUI toolkit focused on simplicity.
- [guanchzhou/c3s](https://github.com/guanchzhou/c3s) - Kubernetes terminal interface written in Zig. AI-assisted.
- [zig-nostr/plaza](https://github.com/zig-nostr/plaza) - A Nostr client for macOS and Linux on the Native SDK: a hand-written feed view drawn by the toolkit, no WebView, rendered from an in-process LMDB store. AI-assisted.
- [JonathanRiche/verde](https://github.com/JonathanRiche/verde) - Native multi-agent coding desktop workspace. Use with Claude Code, Codex, Cursor, Grok and OpenCode. AI-generated.
- [getvelvet/velvet](https://github.com/getvelvet/velvet) - TV UI engine written in Zig (Clay layout + OpenGL ES 3.0 for Android TV/Fire TV and wasm32 for LG webOS, in [client-tv/engine](https://github.com/getvelvet/velvet/tree/master/client-tv/engine)), paired with a Rust media server. [getvelvet.tv](https://getvelvet.tv). AI-assisted.

### Game Development

- [Mach](https://github.com/hexops/mach) - A game engine & graphics toolkit for the future. machengine.org.
- [zig-gamedev/zig-gamedev](https://github.com/zig-gamedev/zig-gamedev) - Building game development ecosystem for @ziglang.
- [ryupold/zecsi](https://github.com/ryupold/zecsi) - Small game framework made with Zig utilizing the awesome raylib.
- [wendigojaeger/ZigGBA](https://github.com/wendigojaeger/ZigGBA) - Work in progress SDK for creating Game Boy Advance games using Zig programming language.
- [zPSP-Dev/Zig-PSP](https://github.com/zPSP-Dev/Zig-PSP) - A project to bring the Zig Programming Language to the Sony PlayStation Portable.
- [prime31/zig-gamekit](https://github.com/prime31/zig-gamekit) - Companion repo for Zig-renderkit for making 2D games.
- [Jack-Ji/jok](https://github.com/Jack-Ji/jok) - A minimal 2d/3d game framework for Zig.
- [star-tek-mb/Paradise](https://github.com/star-tek-mb/Paradise) - Paradise is a WebAssembly first game engine written in Zig.
- [zkburke/quanta](https://github.com/zkburke/quanta) - A game engine/framework written in and for Zig.
- [andrewrk/tetris](https://github.com/andrewrk/tetris) - A simple tetris clone written in Zig programming language. [www.youtube.com/watch?v=AiintPutWrE](https://www.youtube.com/watch?v=AiintPutWrE).
- [DanB91/Zig-Playdate-Template](https://github.com/DanB91/Zig-Playdate-Template) - Starter code for a Playdate program written in Zig.
- [foxnne/aftersun](https://github.com/foxnne/aftersun) - Top-down 2D RPG.
- [4imothy/termy48](https://github.com/4imothy/termy48) - A 2048 game to run in terminal.
- [ajTronic/zetr](https://github.com/ajTronic/zetr) - An aesthetic tetris clone for the terminal written in Zig.
- [andrewrk/clashos](https://github.com/andrewrk/clashos) - Multiplayer arcade game for bare metal Raspberry Pi 3 B+.
- [MasterQ32/Ziguana-Game-System](https://github.com/MasterQ32/Ziguana-Game-System) - A retro-style gaming console running on bare x86 metal written in Zig.
- [Srekel/zag](https://github.com/Srekel/zag) - Game dev project written in Zig and C.
- [TM35-Metronome/metronome](https://github.com/TM35-Metronome/metronome) - A set of tools for modifying and randomizing Pokémon games. [tm35-metronome.github.io/](https://tm35-metronome.github.io/).
- [Akuli/curses-minesweeper](https://github.com/Akuli/curses-minesweeper) - Minesweeper game written in curses with Zig.
- [thejoshwolfe/legend-of-swarkland](https://github.com/thejoshwolfe/legend-of-swarkland) - Turn-based action fantasy puzzle game inspired by NetHack and Crypt of the Necrodancer. [wolfesoftware.com/legend-of-swarkland/](https://wolfesoftware.com/legend-of-swarkland/).
- [emekoi/ziglet](https://github.com/emekoi/ziglet) - A small Zig game library.
- [kristianhasselknippe/zig-game-engine](https://github.com/kristianhasselknippe/zig-game-engine) - Learning Zig through game engine.
- [TM35-Metronome/tm35-nds](https://github.com/TM35-Metronome/tm35-nds) - A library for working with Nintendo DS roms.
- [fabioarnold/snake-zig](https://github.com/fabioarnold/snake-zig) - A simple snake game written in the Zig programming language using OpenGL 2.
- [Stenodyon/blink](https://github.com/Stenodyon/blink) - A game about building logic with lasers.
- [tiehuis/zstack](https://github.com/tiehuis/zstack) - Line-race tetris mode in Zig.
- [godot-zig/godot-zig](https://github.com/godot-zig/godot-zig) - Zig bindings for Godot 4.
- [nitanmarcel/ScriptHookVZig](https://github.com/nitanmarcel/ScriptHookVZig) - Library to write GTA V mods in Zig.
- [PixelGuys/Cubyz](https://github.com/PixelGuys/Cubyz) - Voxel sandbox game with a large render distance, procedurally generated content and some cool graphical effects.
- [deckarep/dungeon-rush](https://github.com/deckarep/dungeon-rush) - An SDL snake style game ported to Zig. Originally written in C.
- [ringtailsoftware/zigtris](https://github.com/ringtailsoftware/zigtris) - Zigtris, a terminal tetris.
- [ringtailsoftware/zoridor](https://github.com/ringtailsoftware/zoridor) - Zoridor, a Quoridor game for terminal and web with a machine opponent.
- [ringtailsoftware/zero-jetpack](https://github.com/ringtailsoftware/zero-jetpack) - Zero-Jetpack a web game about Ziguanas carrying eggs.
- [six519/YieArKUNGFUZig](https://github.com/six519/YieArKUNGFUZig) - A Yie Ar Kung-Fu clone created in Zig with raylib.
- [captkirk88/zevy-raylib](https://github.com/captkirk88/zevy-raylib) - Framework for building games in Zig using raylib-zig and zevy-ecs.
- [captkirk88/zevy-ecs](https://github.com/captkirk88/zevy-ecs) - ECS similar to rust Bevy supporting very similar systems params support + more.
- [Avokadoen/ecez](https://github.com/Avokadoen/ecez) - An archetype based ECS library written in pure Zig.
- [darltrash/zcutenet](https://codeberg.org/darltrash/zcutenet) - A cute_net.h binding and wrapper for Zig, for realtime networking.
- [Avokadoen/ecez_vulkan](https://github.com/Avokadoen/ecez_vulkan) - A scene editor built on [ecez](https://github.com/Avokadoen/ecez) and Vulkan.
- [GasInfinity/zitrus](https://codeberg.org/GasInfinity/zitrus) - A 3DS SDK with all the bells and whistles in pure Zig.
- [deckarep/CosmicInvaders](https://github.com/deckarep/CosmicInvaders) - A pixel-art Space Invaders + Tower Defense game written in Zig with raylib.
- [MASS4/MEGA4/Turian](https://gitlab.com/mass4org/mega4/turian) - A component-based 3D game engine + editor built entirely in Zig with a Unity-style workflow.
- [raylib-zig/raylib-zig](https://github.com/raylib-zig/raylib-zig) - Manually tweaked, auto-generated raylib bindings for Zig.

### Audio Processing

- [orhun/linuxwave](https://github.com/orhun/linuxwave) - Generate music from the entropy of Linux 🐧🎵. [orhun.dev/linuxwave/](https://orhun.dev/linuxwave/).
- [hexops/mach-sysaudio](https://github.com/hexops/mach-sysaudio) - Cross-platform low-level audio IO in Zig.
- [Hejsil/zig-midi](https://github.com/Hejsil/zig-midi) - Zig-midi.
- [7czl/zvgm](https://codeberg.org/7czl/zvgm) - Sega Mega Drive/Genesis sound-chip emulator and VGM player written in Zig, with a browser player and reusable library. AI-assisted.

### Image and Video Processing

- [zigimg/zigimg](https://github.com/zigimg/zigimg) - Zig library for reading and writing different image formats.
- [ryoppippi/zigcv](https://github.com/ryoppippi/zigcv) - Opencv bindings for Zig.
- [kassane/libvlc-zig](https://github.com/kassane/libvlc-zig) - Zig bindings for libVLC media framework.
- [marler8997/image-viewer](https://github.com/marler8997/image-viewer) - An image-viewer experiment written in Zig.
- [bfactory-ai/zignal](https://github.com/bfactory-ai/zignal) - Image processing library in Zig, heavily inspired by dlib.
- [brian-sinquin/mimg](https://github.com/brian-sinquin/mimg) - A chained-modifiers Image processing Command-line tool.
- [dmtrKovalenko/odiff](https://github.com/dmtrKovalenko/odiff) - ODiff - A very fast SIMD-first image comparison library (with Node.js API).
- [foxnne/pixi](https://github.com/foxnne/pixi) - Pixel art and animation editor written in Zig.
- [freref/fancy-cat](https://github.com/freref/fancy-cat) - PDF reader inside the terminal.

## Interoperability

### FFI Bindings

Zig wrappers and bindings for existing C/C++ libraries, providing idiomatic Zig APIs.

- [natecraddock/ziglua](https://github.com/natecraddock/ziglua) - Zig bindings for the Lua C API.
- [sackosoft/zig-luajit](https://github.com/sackosoft/zig-luajit) - Zig bindings for the LuaJIT C API.
- [mitchellh/zig-objc](https://github.com/mitchellh/zig-objc) - Objective-C runtime bindings for Zig (Zig calling ObjC).
- [fulcrum-so/ziggy-pydust](https://github.com/fulcrum-so/ziggy-pydust) - A toolkit for building Python extensions in Zig. [pydust.fulcrum.so/](https://pydust.fulcrum.so/).
- [katafrakt/zig-ruby](https://github.com/katafrakt/zig-ruby) - This repo contains an experiment of building a Ruby extension with Zig programming language. It implements a slightly altered version of 100 doors from Rosetta Code.
- [ExpidusOS/zig-flutter](https://github.com/ExpidusOS/zig-flutter) - Flutter with Zig.
- [lassade/c2z](https://github.com/lassade/c2z) - C++ to Zig bindings and transpiler.
- [floooh/sokol-zig](https://github.com/floooh/sokol-zig) - Zig bindings for the sokol headers.
- [jiacai2050/zig-curl](https://github.com/jiacai2050/zig-curl) - Zig bindings for libcurl.
- [jiacai2050/zig-rocksdb](https://github.com/jiacai2050/zig-rocksdb) - Zig bindings for RocksDB.
- [jiacai2050/zig-jemalloc](https://github.com/jiacai2050/zig-jemalloc) - Zig allocator baked by jemalloc.
- [arshidkv12/zig-php](https://github.com/arshidkv12/zig-php) - Write PHP extension in Zig.
- [OnlyF0uR/pqc-zig](https://github.com/OnlyF0uR/pqc-zig) - Zig bindings and abstractions for [PQClean](https://github.com/PQClean/PQClean/), post-quantum cryptography.
- [happystraw/phpz](https://github.com/happystraw/phpz) - Build PHP extensions with Zig.
- [pedronaugusto/zjolt](https://github.com/pedronaugusto/zjolt) - Zig bindings for Jolt Physics — the whole runtime, from shapes and the step to constraints, characters, vehicles, ragdolls, soft bodies and hair. AI-assisted.
- [pedronaugusto/zecs](https://github.com/pedronaugusto/zecs) - Zig bindings for flecs, Sander Mertens's entity component system — vendored byte for byte. AI-assisted.
- [pedronaugusto/ztypeset](https://github.com/pedronaugusto/ztypeset) - Text shaping and glyph rasterisation for Zig: vendored FreeType, HarfBuzz, SheenBidi and libunibreak behind one package. AI-assisted.
- [pedronaugusto/zozz](https://github.com/pedronaugusto/zozz) - Zig bindings for the ozz-animation runtime — skeletal animation sampling. AI-assisted.
- [pedronaugusto/zmeshopt](https://github.com/pedronaugusto/zmeshopt) - Zig bindings for meshoptimizer — mesh indexing, optimization, simplification, compression and meshlet building. AI-assisted.
- [pedronaugusto/zcgltf](https://github.com/pedronaugusto/zcgltf) - Zig bindings for cgltf — glTF 2.0 parsing, validation, accessor reading and writing. AI-assisted.
- [pedronaugusto/zrecast](https://github.com/pedronaugusto/zrecast) - Zig bindings for recastnavigation — navmesh baking, path queries, off-mesh links, dynamic obstacles through a tile cache and crowd steering. AI-assisted.

### Build with Zig

Existing C/C++ projects that have replaced their original build systems with Zig's build system, enabling seamless cross-compilation and dependency management via `zig build`.

- [libz](https://github.com/andrewrk/libz) - Library zlib with the build system replaced by Zig.
- [libmp3lame](https://github.com/andrewrk/libmp3lame) - Library libmp3lame with the build system replaced by Zig.
- [libvorbis](https://github.com/andrewrk/libvorbis) - Library libvorbis with the build system replaced by Zig.
- [libogg](https://github.com/andrewrk/libogg) - Library libogg with the build system replaced by Zig.
- [nasm](https://github.com/andrewrk/nasm) - Library nasm with the build system replaced by Zig.
- [FFmpeg](https://github.com/andrewrk/ffmpeg) - Library FFmpeg with the build system replaced by Zig.
- [libebur128](https://github.com/andrewrk/libebur128) - Library libebur128 with the build system replaced by Zig.
- [pulseaudio](https://github.com/andrewrk/pulseaudio) - Library pulseaudio with the build system replaced by Zig.
- [libchromaprint](https://github.com/andrewrk/libchromaprint) - Library chromaprint with the build system replaced by Zig.
- [libxlsxwriter](https://github.com/jmcnamara/libxlsxwriter) - A C library for creating Excel XLSX files, build system replaced by Zig.
- [raylib](https://github.com/raysan5/raylib/) - A simple and easy-to-use library to enjoy videogames programming.
- [openssl](https://github.com/kassane/openssl-zig) - TLS/SSL and crypto library (uses Zig Build).
- [wolfssl](https://github.com/kassane/wolfssl) - Library WolfSSL Using Zig Build.
- [fmt](https://github.com/kassane/fmt) - A modern formatting library (uses Zig build-system).
- [boost unordered](https://github.com/kassane/unordered) - Boost.org unordered module (uses Zig build).
- [boost async](https://github.com/kassane/cobalt) - Coroutines for C++20 & asio (uses Zig build for testing).
- [json](https://github.com/kassane/json) - Library JSON for Modern C++ (uses Zig build-system).
- [context](https://github.com/kassane/context) - Library `boost.context` using Zig build.
- [fiber](https://github.com/kassane/fiber) - Userland threads using Zig build.
- [outcome](https://github.com/kassane/outcome) - Provides very lightweight `outcome<T>` and `result<T>` (non-Boost edition) (uses Zig build-system).
- [Standalone](https://github.com/kassane/Standalone-Server) - An Asio standalone C++ HTTP/S Server (uses Zig build-system).
- [asio](https://github.com/kassane/asio) - The Asio C++ Library with Zig build-system.
- [observable](https://github.com/kassane/observable_unique_ptr) - Unique-ownership smart pointers with observable lifetime.
- [Catch2](https://github.com/kassane/Catch2) - A modern, C++-native, test framework for unit-tests, TDD and BDD - using C++14, C++17 and later (C++11 support is in v2.x branch, and C++03 on the Catch1.x branch) - uses Zig build-system.
- [cppfront](https://github.com/kassane/cppfront-zigbuild) - Build Cppfront with Zig build.
- [hana](https://github.com/kassane/hana) - Your standard library for metaprogramming.
- [intrusive](https://github.com/kassane/intrusive) - Boost.org intrusive module.
- [range](https://github.com/kassane/range-v3) - The Range library for C++14/17/20, basis for C++20's std::ranges.
- [benchmark](https://github.com/kassane/benchmark) - A microbenchmark support library. First posted on [Ziggit](https://ziggit.dev/t/is-there-a-list-of-projects-that-has-been-zigged/1785).
- [boring_tls](https://github.com/Thomvanoorschot/boring_tls) - Google's BoringTLS client and server. Adds TLS to any (including non standard library) TCP/HTTP traffic.
- [libui-ng](https://github.com/happystraw/libui-ng) - Library libui-ng (a portable GUI library for C) with the build system replaced by Zig.

### Zig Progress Protocol

The [Zig Progress Protocol](https://andrewkelley.me/post/zig-new-cli-progress-bar-explained.html#the-zig-progress-protocol-specification) lets a worker send progress updates to a supervisor through a pipe. Updates describe tasks and subtasks with completed and total item counts. The protocol has potential for wide adoption across languages and ecosystems, but remains little used outside Zig tooling. Use it in your projects to help make it a de facto standard for command-line progress reporting.

- [zpg](https://github.com/asciimoth/zpg) - CLI supervisor that runs commands and displays their progress tree in the terminal. AI-assisted.
