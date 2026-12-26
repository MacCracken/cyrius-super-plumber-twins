# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- **Cyrius toolchain 5.6.26 → 6.7.24.** `cyrius.cyml` now names only the stdlib modules that the code uses: `string`, `alloc` and `syscalls`, plus `assert` and `bench` for the tests. It listed 19 modules, among them mabda, sankoch and sigil, which nothing uses yet. `lib/` goes from 71 files to 21, and the new `cyrius.lock` records their checksums. The build warned of 16 undefined functions and of a wrong syscall argument count, all in library code, and warns of nothing now. The binary goes from 441,328 to 41,672 bytes.
- The program greets as `cyrius-super-plumber-twins`, and the three files in `tests/` carry that name. They still said `cyrius-super-plumber-bros`, the name before ADR 0004.
- The program, the tests, the fuzz stub and the benchmark end in a bare `_entry();`, which exits through `sys_exit_group`. The three files in `tests/` used the literal call number 60, which on AGNOS is `winsize`.
- CI also checks `lib/` against the lock, checks format and lint, runs the program, and runs the fuzz and benchmark stubs. Both workflows download the Cyrius installer first and then run it; their hand-written steps left no `~/.cyrius/versions/`, which 6.7.24 needs. The actions are pinned to commits. A release is built with `CYRIUS_DCE=1` (8,720 bytes) and comes with `SHA256SUMS`.

### Fixed
- CI ran no test. Its test step named `src/test.cyr`, a file that never existed, and Cyrius 5.6.26 reported success for it. It runs `cyrius test` now, which finds the suite in `tests/`. README and CLAUDE.md gave the same wrong command.
- The release workflow could not start: it calls `ci.yml`, which did not allow that (`workflow_call` was missing).
- The benchmark crashed: it called a function `bench` that the stdlib does not have.
- In the suite, `assert(1, …)` could not fail; two checks on `strlen` and `alloc` replace it. The suite exits 1 on any failure. It exited with the number of failures, and an exit status has only 8 bits: with Cyrius 5.6.26, 256 failures read as a pass.
- README, `docs/development/state.md` and `cyrius.cyml` now say which of the planned libraries can be used today. mabda, sankoch and sigil come with the toolchain; impetus, shravan and hisab are separate Cyrius libraries; kiran is still a Rust crate and has to be ported first. README and `state.md` said that all of them come from the Cyrius stdlib. README also said that impetus has no joint constraints yet; 2.1.0 has them.
- README, `state.md` and the design page called the twins' names undecided; ADR 0005 names them. README, CLAUDE.md, `state.md` and the roadmap now list ADRs 0005 and 0006. The roadmap called 0.1.0 shipped, but it was never tagged. The sister game cyrius-braid is cyrius-brynns-tale now, and an original game rather than a homage. Two links to pages that GitHub does not have are plain text.

## [0.1.0]

### Added
- Initial project scaffold
