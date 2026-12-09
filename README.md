# labs

Deliberately vulnerable programs, each paired with a fixed version, an
exploit driver that checks both, and a walkthrough. Five weakness
classes (remote code execution, SQL injection, path traversal, SSRF and
insecure deserialization) across nineteen variants in C, C++, Python,
Ruby, Go, Rust and Node.js.

> [!WARNING]
> **This code is vulnerable on purpose.** Build and run it on your own
> machine or in a throwaway VM or container, never on a host anything
> else can reach. The targets execute injected shell commands, `eval`
> attacker input, unpickle untrusted bytes and read files outside their
> root, exactly as written.

## What it is

Every variant is the same set of five files:

| File | Role |
| ---- | ---- |
| `<prefix>_vulnerable.<ext>` | The buggy program, with the bugs marked in comments |
| `<prefix>_fixed.<ext>` | The patched program; `diff` it against the vulnerable one |
| `exploit.py` | Fires each payload at both programs and reports what landed |
| `README.md` | What the bugs are, how to trigger them by hand |
| `WALKTHROUGH.md` | Why each bug exists, how the exploit works, what the attacker gains and why the fix holds |

The driver does not stop at "it crashed" or "the marker appeared in the
output". Each check records what was **expected** (the payload lands on
the vulnerable program and misses the fixed one) and what actually
**happened**, then compares the two. A lab that silently stops being
exploitable, or a fix that stops holding, shows up as a `FAIL` and a
non-zero exit status, so the whole tree doubles as a regression test.

```
  #  CHECK                  TARGET      OUTCOME    EXPECTED   STATUS  DETAIL
  --------------------------------------------------------------------------------
  1  tautology injection    vulnerable  EXPLOITED  EXPLOITED  PASS    all three users returned
  2  UNION data extraction  vulnerable  EXPLOITED  EXPLOITED  PASS    seeded secret returned
  3  tautology injection    fixed       BLOCKED    BLOCKED    PASS    tautology rows absent
  4  UNION data extraction  fixed       BLOCKED    BLOCKED    PASS    seeded secret absent
```

Evidence is strict on purpose. The fixed programs often echo a rejected
payload back (`unknown command: ; id; echo INJECTED`), so a plain
substring search would report exploits that never happened. The shared
harness counts a marker only when it appears on a line of its own, or
when the output shows the injected command's own result, such as a
`uid=` line from `id`.

## Who it is for

- **Code reviewers** who want to recognise these bugs in an unfamiliar
  language. The same weakness appears in up to seven languages, with
  the same file names and the same driver output in each, so the
  variants read side by side.
- **People learning exploitation** who want a small, honest target with
  a driver that says what worked and why, rather than a CTF binary.
- **Anyone writing a fix** who wants to see the right one next to the
  classic wrong one. [`exploit/CWES.md`](exploit/CWES.md) covers each
  weakness once, across every language it appears in, with the general
  fix pattern and what to look for in review.

## The labs

| Technique | Language | Vulnerable | Fixed | Checks |
| --------- | -------- | ---------- | ----- | -----: |
| [RCE](exploit/RCE/) | [C](exploit/RCE/c/) | Command injection via `system()` (CWE-78), stack overflow via `strcpy` (CWE-121) | Bounded copy, allow-list, `fork()` + `execlp()` | 5 |
| | [C++](exploit/RCE/cpp/) | Command injection via `system()` (CWE-78), stack overflow via `strcpy` (CWE-121) | Bounded copy, allow-list, `execv` | 5 |
| | [Python](exploit/RCE/python/) | Command injection via `os.system` (CWE-78), `eval()` (CWE-95) | Allow-list, `subprocess` without a shell | 4 |
| | [Ruby](exploit/RCE/ruby/) | Command injection via `Kernel#system` (CWE-78), `eval()` (CWE-95) | Allow-list, no shell, no `eval()` | 4 |
| | [Go](exploit/RCE/go/) | Command injection via `sh -c` (CWE-78), `text/template` injection (CWE-1336) | No shell, no user-supplied templates | 4 |
| | [Rust](exploit/RCE/rust/) | Command injection via `sh -c` (CWE-78), stack overflow in `unsafe` (CWE-120) | No shell, no `unsafe` | 4 |
| | [Node.js](exploit/RCE/node/) | Command injection via `child_process.exec` (CWE-78), `eval()` (CWE-95) | No shell, no `eval()` | 4 |
| [SQLi](exploit/SQLi/) | [C](exploit/SQLi/c/) | Tautology and UNION extraction through the sqlite3 C API (CWE-89) | Prepared statement, bound parameter | 4 |
| | [Python](exploit/SQLi/python/) | Tautology and UNION extraction (CWE-89) | Bound parameter | 4 |
| | [Node.js](exploit/SQLi/node/) | Tautology and UNION extraction with `node:sqlite` (CWE-89) | Bound parameter | 4 |
| [PathTraversal](exploit/PathTraversal/) | [C](exploit/PathTraversal/c/) | Caller's filename joined to the served root unchecked (CWE-22) | Canonicalise, reject anything outside the root | 2 |
| | [Python](exploit/PathTraversal/python/) | Same (CWE-22) | Same | 2 |
| | [Node.js](exploit/PathTraversal/node/) | Same (CWE-22) | Same | 2 |
| | [Go](exploit/PathTraversal/go/) | Same (CWE-22) | Same | 2 |
| [SSRF](exploit/SSRF/) | [Python](exploit/SSRF/python/) | Fetches any URL, follows redirects (CWE-918) | HTTP(S) only, host allow-list, no redirects | 2 |
| | [Node.js](exploit/SSRF/node/) | Same (CWE-918) | Same | 2 |
| | [Go](exploit/SSRF/go/) | Same (CWE-918) | Same | 2 |
| [Deserialization](exploit/Deserialization/) | [Python](exploit/Deserialization/python/) | `pickle.loads()` on untrusted bytes: code execution (CWE-502) | Restricted unpickler | 2 |
| | [Ruby](exploit/Deserialization/ruby/) | `Marshal.load()` on untrusted bytes: forged admin flag (CWE-502) | Data-only document, trusted fields rebuilt | 2 |

Nineteen variants, sixty checks. Every variant has a walkthrough.

The RCE labs pair command injection, which every language can commit,
with each language's own way of turning data into code: a stack
overflow where memory is unsafe, `eval()` or template injection where
it is not. The two deserialization labs show one CWE with two different
consequences: Python's `pickle` can call functions, Ruby's `Marshal`
only rebuilds state, so their fixes differ too.

## Layout

Technique first, language second. The subject is the weakness; the
languages are different spellings of it.

```
exploit/
├── justfile            every task: build, test, clean, docker
├── Dockerfile          pinned Linux toolchain
├── CWES.md             each weakness once, across every language
├── shared/harness.py   verdict logic shared by every driver
├── RCE/
│   ├── shared/         fixtures common to the technique (do_command.sh)
│   ├── c/  cpp/  python/  ruby/  go/  rust/  node/
├── SQLi/
│   ├── shared/         seed.sql
│   ├── c/  python/  node/
├── PathTraversal/
│   ├── shared/         public/ (the served root) and private/flag.txt
│   ├── c/  python/  node/  go/
├── SSRF/
│   ├── shared/         allowed_hosts.txt
│   ├── python/  node/  go/
└── Deserialization/
    ├── shared/         payload builders (make_payload.py, make_payload.rb)
    └── python/  ruby/
```

[`exploit/README.md`](exploit/README.md) has the full tree, the naming
conventions and the checklist for adding a language.

## Running

You need [`just`](https://github.com/casey/just) and Python 3 for the
drivers, plus the toolchain of each language you run: `clang` and a C++
compiler, Go 1.21 or later, `rustc`, Ruby, SQLite's C library for the
C SQL injection lab, and Node.js 22.13 or later (the SQL injection lab
uses `node:sqlite`).

Run everything:

```sh
cd exploit
just test
```

One technique, or one language:

```sh
just sqli-test          # rce-test, sqli-test, pt-test, ssrf-test, des-test
just rce-rust-test      # <technique>-<language>-test
just --list             # every recipe
```

Or call a driver directly. Compiled targets are built for you if they
are missing:

```sh
cd exploit/SQLi/python
python3 exploit.py
```

`just clean` removes every build artifact.

### In a container

`just docker-test` builds a pinned Debian image with every toolchain and
runs the whole suite inside it. The source is mounted read-only and
built in a scratch copy, so Linux binaries never overwrite your own. Use it when your platform's results differ from the
walkthroughs: a smashed stack frame dies with `SIGSEGV` on x86-64 and
`SIGBUS` on arm64, and compiler versions move the stack layout.
`just docker-shell` opens a shell in the same image.

On macOS with Apple clang, the C lab's stack-canary check reports `SKIP`
rather than `PASS`: whether the overflow crashes before the canary is
checked depends on the compiler, so the driver does not treat that
outcome as a failure.

## Scope

Every target runs locally and acts only on its own process. The SSRF drivers start a
local listener and a target on ephemeral ports bound to `127.0.0.1`.
Nothing contacts an external host. The `api.example.com` in the SSRF
allow-list is a configuration value and is never fetched.

## Licence

MIT, see [LICENSE](LICENSE).
