<p align="center">
  <img src="assets/GOW3_capa_README_EN_1280x720.png"
       alt="God of War III — Native Recompilation — Celso Matos Junior"
       width="900">
</p>

🇧🇷 [Português](README.md) | 🇺🇸 **English**

# God of War III — Native PC Recompilation

An independent **static recompilation** project for **God of War III**, originally released on PlayStation 3, aiming to
run it natively on Windows while preserving its original identity and tapping into the potential of modern hardware.

Conceived and led by **Dr. Celso Matos Junior**, with development assisted by artificial intelligence and built upon the
work of many developers and community projects, especially:

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**, by sp00nznet (Ned Heller) and contributors: the recompilation
  base, the runtime and the tools;
- **the [RPCS3](https://github.com/RPCS3/rpcs3) team**: the reused RSX renderer and the reference for the game's
  behavior;
- **Arnaldo Lima**, author of [God of War: Ascension for PC](https://github.com/arnaldolima1/gow-ascension-pc), whose
  work was adapted into the integration bridge for the RSX renderer.

Full credits, permissions and licenses: [Credits and licenses](docs/CREDITOS_E_LICENCAS.md) (in Portuguese).

> **This repository does not distribute the game, firmware, keys, saves or executables generated from the game.** Each
> player must use their own legal copy.

---

## Download and beta status

**Beta in preparation. There is no version to download yet.**

The first public beta will be made available in the **Releases** section of this repository, once the necessary testing
and validation are complete. Versions or copies found elsewhere are not from this project.

The beta will come as the **GOW3 Launcher**, a program that builds the game on each player's PC from their own copy. The
launcher neither includes nor decrypts game files, and the first beta will be limited to the **BCES00510 01.00** edition.
How it will work and what will be needed: [Installation](docs/INSTALACAO.md) (in Portuguese).

---

## About the author and the origin of the project

I am 47 years old and have been a gamer since the days of the Atari 2600. I have had the privilege of following the
evolution of video games, generation after generation, and despite the responsibilities of adult life, I never stopped
playing.

I am a huge fan of the God of War series, and God of War III is my favorite game of all time. For years, I hoped this
classic would receive a native PC version. While following the rise of several recompilation projects, I decided to take
on this challenge myself.

What began as a dream turned into months of intense work, research, discoveries and achievements.

My goal is to preserve God of War III exactly as I learned to love it on the PlayStation 3, in its original essence,
allowing it to be experienced with the visual quality and smoothness that modern hardware can offer.

Above all, this project is a tribute from a lifelong gamer to his favorite game.

---

## Current status — where we are (01/02/2027)

| Area | Status |
|---|---|
| PPU code recompilation | ✅ the entire executable: 11,482 functions translated |
| SPU programs | ✅ the programs and job modules used in the tested scenes |
| Opening, videos, menus, combat and saves | ✅ working in the tested areas |
| Graphics | ✅ RPCS3's RSX renderer (Vulkan), integrated through a bridge |
| Campaign progression | ❔ tested up to the Tomb of Ares; the full campaign has not been validated yet |
| GOW3 Launcher (public installation) | 🧪 in testing; versions 0.1 to 0.4, none published |
| Performance target | 60 real FPS, without frame generation |

### Performance: development reference and package

The two results below come from different situations and **should not be confused**.

**Development reference** — the game built on the development PC (Ryzen 9 5950X and Radeon RX 9070 XT), with data that
is currently generated only there:

| Measurement | Gaia horde | Start of Gaia |
|---|---|---|
| 12/23/2026, 120 s window (protocol v1.4) | **39.5 real FPS** | **39.9 real FPS** |
| Since 12/30/2026, short window (benchmark v1.5), with EDGE on 4 SPUs | ~38.4 FPS | ~37.5 FPS |

The two windows measure different stretches and cannot be compared with each other. Details in
[Performance](docs/DESEMPENHO.md) (in Portuguese).

**Launcher package** — the game built by the GOW3 Launcher does not yet match the reference. In a preliminary comparison
of 6 pairs per scenario (01/02/2027), it was about **6% to 7% slower**. This is an indication, not the official
measurement; the differences between the two are being measured one by one.

These numbers apply to that machine, those scenarios and those dates, and are not a guarantee for any other PC.

### Known limitations

- The graphics card stopped responding a few times during testing; the cause has not been determined yet.
- There is a rare hang at startup, with no known cause yet.
- The launcher has been tested on only one PC; clean Windows installs, other PCs and physical controllers have not been
  tested yet.
- Without FFmpeg, the videos show a black screen; how it will be obtained in the beta is being defined.

Full list: [Known issues](docs/PROBLEMAS_CONHECIDOS.md) (in Portuguese).

### Launcher progress

Already checked on one PC: building from scratch in about 33 minutes, gameplay and saves, 30 launches, cancel and resume,
and the game in a folder with accented characters (a defect that froze combat in that case was fixed). In progress:
investigating the performance gap, requiring proof that the mandatory preparation step finished before enabling "Play",
solving the videos and validating the final package. What is left before the beta: [Next steps](docs/PROXIMOS_PASSOS.md)
(in Portuguese).

---

## Our goals

- Run God of War III natively on PC.
- Preserve the original artistic fidelity and gameplay.
- Achieve higher resolutions and higher frame rates.
- Reach 60 real FPS, without relying on frame generation.
- Continuously improve stability, performance and compatibility.
- Provide a simple and accessible installation experience.

**First, fidelity, functionality and stability:** correct logic, faithful image, reliable controls, videos and audio,
preserved saves, progression validated across the whole campaign, and an installation that works outside the development
PC.

**Then, performance and modern features:** 45 and 60 real frames per second; later, higher resolutions, graphics and
control options, and other aspect ratios. These are goals, not delivered features. Raising the frame rate, for example,
requires checking physics, animations and game timing.

In the future, the intention is to use this foundation for the other God of War games on PlayStation 3. Today, God of War
III is the only title in development, and no other game is supported.

---

## What we are building

The PlayStation 3 uses the **Cell** processor: a main PowerPC core, the **PPU**, and six auxiliary processors, the
**SPUs**, each with its own memory. Emulators such as RPCS3 translate this code while the game runs. Here the translation
happens **ahead of time**: the game's code becomes C/C++ code, which is compiled once for Windows x64 and runs directly on
the PC's processor. This is **static recompilation**.

Translating the code is not enough. A **runtime** is also needed — the layer that plays the role of the console: the
system services the game uses, the scheduling of SPU tasks (SPURS and the jobs of the EDGE graphics library), memory,
synchronization between processors, controllers, videos and saves.

The image is drawn by RPCS3's **RSX** renderer, in Vulkan, which receives the graphics commands from the recompiled game.

How it all fits together: [Architecture](docs/ARQUITETURA.md) (in Portuguese).

---

## What is the relationship with RPCS3?

The project has its own engineering and is not a front end for running the game in the emulator.

- **Game code:** the PPU and SPU code runs **recompiled**, as a native PC program. It is not emulated.
- **Reused renderer:** the image is drawn by RPCS3's RSX renderer. **RPCS3's RSX renderer is integrated through a bridge
  adapted from the work of Arnaldo Lima.**
- **Behavior reference:** RPCS3 serves as the reference for comparing behavior, image and performance.

The public program does not decrypt files or invoke tools that do: the player provides compatible files they have
prepared themselves.

---

## Journey and key milestones

| When | Milestone |
|---|---|
| October 2026 | Launcher on top of RPCS3, ps3recomp audit and executable analyzer |
| 10/28–29/2026 | Entire game translated and compiled; first native run: logo, opening, menu and first level |
| November 2026 | RPCS3 RSX bridge, custom SPU task executor, native EDGE kernels, synchronization fixes, saves |
| 12/04/2026 | 30 real frames per second reached |
| 12/09–11/2026 | New frozen benchmark, with two Gaia scenarios |
| 12/17/2026 | Native executor for the ModelServerPrep list (wid 4): ~39.2 FPS in both scenarios |
| 12/23/2026 | GPU commands submitted every 250 draws: 39.5 and 39.9 FPS; fix for a rare hang at startup |
| 12/30/2026 | EDGE on 4 SPUs (+1.3% and +2.0%); clean shutdown; personal beta frozen |
| 01/01–02/2027 | GOW3 Launcher: feasibility analysis and test versions 0.1 to 0.4, none published |

Full timeline: [History and evolution](docs/EVOLUCAO.md). Attempts that did not help:
[Discarded attempts](docs/TENTATIVAS_DESCARTADAS.md) (both in Portuguese).

---

## How we verify

Every change goes through several steps before it is accepted: hypothesis and criteria recorded before measuring;
correctness checks (comparison against the translated version and replay of recorded SPU jobs); 30 or more launches; an
in-game A/B comparison with 60 pairs per scenario and criteria fixed in advance; long tests and checks of saves and image.
Every change ships with a switch to turn it off.

Limits of the conclusions:

- compiling is not the same as working;
- a result applies only to what was tested: the machine, the scenarios and the date;
- "no difference detected" does not prove equality, and an inconclusive result is recorded as inconclusive;
- there is currently a single measurement machine.

Details: [Testing and methodology](docs/TESTES_E_METODO.md) (in Portuguese).

---

## Documentation

The documents below are written in Portuguese.

- [About the project](docs/SOBRE.md)
- [History and evolution](docs/EVOLUCAO.md)
- [Architecture and how it works](docs/ARQUITETURA.md)
- [Performance and benchmarks](docs/DESEMPENHO.md)
- [Testing and methodology](docs/TESTES_E_METODO.md)
- [Discarded attempts](docs/TENTATIVAS_DESCARTADAS.md)
- [Known issues](docs/PROBLEMAS_CONHECIDOS.md)
- [Installation](docs/INSTALACAO.md)
- [Controls, saves and logs](docs/CONTROLES_SAVES_LOGS.md)
- [Next steps](docs/PROXIMOS_PASSOS.md)
- [Credits and licenses](docs/CREDITOS_E_LICENCAS.md)
- [Reporting issues](docs/RELATAR_PROBLEMAS.md)
- [Documentation sources](docs/FONTES.md)

**Legend used in the documents:** ✅ completed and validated · 🧪 in testing or experimental · 📋 planned · ❔ not tested.

### Project principles

- Respect for the original work and its creators.
- Transparency about results and limitations.
- Technical validation of every announced advance.
- Recognition of the developers and projects that contributed to this initiative.
- Respect for licenses and copyright.
- No distribution of proprietary game or firmware files, nor of keys.
- The public program does not decrypt game files.

### Credits

- **[ps3recomp](https://github.com/sp00nznet/ps3recomp)**, by sp00nznet (Ned Heller) and contributors: recompilation
  base, runtime and tools (MIT).
- **[RPCS3](https://github.com/RPCS3/rpcs3)**, team and contributors: reused RSX renderer and behavior reference
  (GPL-2.0).
- **Arnaldo Lima**: the RSX integration bridge and `ps3kit` components, adapted with his permission, and
  [God of War: Ascension for PC](https://github.com/arnaldolima1/gow-ascension-pc), the project's main technical
  reference. Use of the `ascension-native` component was authorized directly by him.
- **Authors of the other dependencies and references**, listed in [Credits and licenses](docs/CREDITOS_E_LICENCAS.md).

Development assisted by **Claude, from Anthropic**, under the direction and supervision of the project's author.

### License

The project's code and documentation are licensed under **GPL-2.0-only** ([LICENSE](LICENSE)). Third-party components
retain their respective licenses — see [Credits and licenses](docs/CREDITOS_E_LICENCAS.md). The project's license does
not cover the game, the firmware or any other content belonging to their respective owners.

God of War is a trademark of Sony Interactive Entertainment. This is an independent, fan-made project, with no official
affiliation with Sony or Santa Monica Studio.
