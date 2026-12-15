# eQuanticOS Documentation Wiki

> 🌐 This page in: **English** · [Português](Home-pt-BR) · [Español](Home-es) · [Français](Home-fr) · [Deutsch](Home-de)

**eQuanticOS** is a Linux distribution built from source, aiming at macOS-level quality on a small
set of reference hardware. Every component, from the kernel and the C library to the update agent
and the display stack, is built here from a pinned, verified source, by a build tool of our own,
[forge](Forge), written in Rust.

The system is built to be **sealed** and **updated atomically**:

- `/usr`, the whole OS, is a read-only erofs image on its own partition. There are two such
  partitions, A and B: a new version is written into the one not running, and switching versions
  is booting another kernel image.
- Updates come over HTTPS with a signed manifest. A version that does not boot clean three times
  is abandoned, and the machine goes back to the one before, on its own.
- Every change is proved by a **boot**: forge boots the image in QEMU and passes only when the
  image itself reports, on its serial console, that it reached the state it should. A screen is
  proved by reading its pixels back.

The whole thing builds on a laptop with nothing but Docker:

```bash
./eqos test disk
```

That builds every component the `disk` image needs, assembles a bootable GPT disk, boots it through
UEFI firmware, and then runs its update scenarios: install, rollback, a forged signature and a
tampered download.

## Where to start

Read these in order the first time. Each page builds on the one before:

1. [Getting Started](GettingStarted): what you need, the first build and the first boot.
2. [Tutorial](Tutorial): add a component, put it in an image, and prove it with a boot.
3. [Recipes](Recipes): how one component is built.
4. [Images](Images): how components become a bootable system.
5. [Testing](Testing): what a test boot checks, and how to write one.
6. [Boot Process](BootProcess): what happens from the firmware to a running system.
7. [Disk Layout](DiskLayout): the partitions, and why `/usr` has two.
8. [Updates and Rollback](Updates): how a new version arrives, and how a bad one leaves.

The sidebar keeps that order, then the sections to open when you need them: **The running system**
(network, trust and graphics), **How it works** (the architecture, forge and the build container),
**Reference** (every command and every package) and **Project** (what each milestone brought, what
comes next, and how to contribute).

## Status

eQuanticOS boots, updates and rolls back in QEMU today, and has its own Wayland compositor, which
shows its clients' windows in its own frames, with rounded corners and shadows, whose titlebars move,
close, maximise and restore them and whose edges resize them,
follows the pointer and draws with OpenGL ES through Mesa's llvmpipe; clients draw with EGL or hand
over dma-bufs, and it draws text in Inter and a top bar with the active app and the clock. It runs
in a logind session, on the system bus every image
with systemd now has. It does not yet have a desktop people would use: the rest of the shell comes
next. The [Changelog](Changelog) lists what each
milestone brought, and the [Roadmap](Roadmap) what comes next, including the first reference
hardware.

## Rules the project keeps

These come from the repository's `CLAUDE.md`, and every page here assumes them:

- **The proof is a boot.** A change to a recipe, an image or forge is done when `./eqos test
  <image>` passes, not when it compiles.
- **Fail loudly.** After a build step that can drop something silently, a recipe checks for it and
  fails the build.
- **Every source is pinned by sha256**, taken from the project's own signed or published checksum.
  When there is none, the page says how the source was checked instead (see [Packages](Packages)).
- **Only the `filesystem` recipe** writes `/bin`, `/sbin`, `/lib`, `/lib64`, `/usr/sbin` or
  `/usr/lib64`: with a merged `/usr` they are symlinks.
- **Key material is never committed or printed.**

## For contributors

The wiki follows the main branch of
[eQuantic/equantic-os](https://github.com/eQuantic/equantic-os). A change that someone building or
running the OS would notice updates the page that describes it in the same pull request, on a branch
of this wiki named exactly like the pull request's, merged into master when the pull request merges;
a milestone adds its entry to the [Changelog](Changelog). [Contributing](Contributing) tells the
whole path of a change, from the issue on the board to the merge.

Pages are written in English first. Each translation lives in `locale/<language>/` as
`<Page>-<language>.md`, with the same headings in the same order, and every page starts with the
line of languages above.
