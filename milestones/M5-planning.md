# CoreX-M5 — Planning

> **Status 2026-12-22: not scoped yet.** Only the pipeline goal is chosen (Peter, 2026-12-22). M5 begins after
> [M4](M4-nessa-dresses-and-climbs.md) closes. Rename this file once M5 has its full scope and a title.

Each milestone has three goals: **one code-heavy, one art, one pipeline** (Peter, 2026-12-22). In M4 the code-heavy goal
is movement, and M5's is expected to be movement too.

| Goal | State |
|---|---|
| **Code-heavy** | Not chosen, but expected to be movement (Peter, 2026-12-22). Pipe and ladder climbing is aimed here (Peter, 2026-12-19) |
| **Art** | Not chosen |
| **Pipeline** | **An experimental Linux build**, below |

---

## Pipeline goal: an experimental Linux build

**In one line:** Jenkins cross-compiles a Linux build on the Windows agent, and a tester plays it on a real Linux PC.

**Why it belongs in CoreX:** Linux is the confirmed secondary platform, as a native build, and nothing about it is
proven. Windows-only plugins, scripts and rendering choices get more expensive to undo as content is added.

### Decided (Peter, 2026-12-22)

- **Cross-compiled from Windows, through Jenkins.** There is no separate Linux build machine.
- **Experimental.**
- **Testing depends on a volunteer** who runs Linux.
- **Mac is not part of this.** It needs a Mac, so it stays aspirational.

### Definition of Done (draft, to agree when M5 is scoped)

- [ ] **A Jenkins job produces a packaged Linux build** on Katana, separate from the weekly Windows job.
- [ ] **A Linux failure never blocks or delays the Windows build.**
- [ ] **It starts on one named Linux PC** (distro, GPU and driver recorded) and reaches the main menu.
- [ ] **Nessa can be walked around the megablock**, with sound.
- [ ] **A controller works**, and its button icons show.
- [ ] **Settings are saved** to the Linux user folder and survive a restart.
- [ ] **The leak audit passes on the Linux package**, the same as on Windows.
- [ ] **A tester can download it**, clearly labelled experimental, with notes on how to run it and send back a log.

### Known work

Checked on Odachi, 2026-12-22. Nothing has been compiled for Linux yet.

| Area | State | Work |
|---|---|---|
| **Engine** | UE 5.9's Linux target files are not installed on Odachi. Katana not checked | Add Linux in the launcher's install options on both |
| **Toolchain** | UE 5.9 needs `v26_clang-20.1.8-rockylinux8`. Odachi has v21 | Install v26 and point `LINUX_MULTIARCH_ROOT` at it |
| **GMC** (movement plugin) | Allows Win64 only, and is installed in the engine. The vendor doesn't test Linux but says users run it there | Copy it into the project, allow Linux, compile from source |
| **Rendering** | The config already targets Vulkan SM6 | Check the toon look, Nanite and frame rate. The biggest unknown |
| **Controller icons** | Set up for Windows only | See [TB — CommonInput Per-Platform Gamepad Glyphs](../technical-briefs/TB-commoninput-platform-gamepad.md) |
| **CI scripts** | `cook.ps1` takes a platform. Publish, acceptance and release notes assume Windows names | Make them platform-aware. The acceptance run can't start a Linux game on Katana, so launching is checked by the tester |
| **Katana** | Runs one platform today | Measure the time and disk space of a second cook. The first is slow, because every Vulkan shader compiles once |

### First step

**Cross-compile the game code with GMC, without cooking any content.** It's small, it tests the main compile risk,
and it can be done before M5 is scoped, so the result can shape how much else fits.

### Not included (draft)

Spicy and SuperSpicy packs · performance targets · Steam Deck tuning · more than one supported distro · Mac

### Open questions

- **Who tests it,** and on what hardware?
- **How often does it build:** after each weekly Windows build, or on demand?

---

## Related

- [CoreX-M4 — Nessa Dresses and Climbs](M4-nessa-dresses-and-climbs.md) · [M3 candidates](M3-candidates.md)
- [TB — CI Cook](../technical-briefs/TB-ci-cook.md) · [Platforms & Tech](../gdd/platforms-and-tech.md)
