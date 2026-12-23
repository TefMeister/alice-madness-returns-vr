# Alice: Madness Returns VR

> ### ⏸️ Paused (2026-12-12)
>
> **A VR mod for Alice: Madness Returns is being made by someone else.**
>
> Work on this project is paused. Everything here stays as it was for anyone who wants to read it.

A VR conversion mod for **Alice: Madness Returns (2011)** — the goal is stereo
rendering and 6DOF head tracking, and ideally motion-controlled combat, built
on the game's **Unreal Engine 3** foundation.

> ### ⚠️ Status: **v0.1.0-alpha released — EARLY DEVELOPMENT, not ready for a playthrough.**
>
> Stereo rendering and 6DOF head tracking work in a headset, and the head-tracking
> scale is now measured (95 game units per metre) rather than guessed. The new scale
> has not been worn yet, there are no motion controls, and nothing is calibrated for
> comfort. Since the release (2026-09-29): a fix for shadows in 3D now runs in the game, still to be
> judged, and is not in a release yet.
>
> 🤢 **Caution: may cause severe motion sickness and discomfort.** Play seated,
> keep it short, take the headset off at the first sign of discomfort. This
> caution stays until the mod is confirmed genuinely comfortable to play.
>
> Get it from the [**Releases page**](https://github.com/TefMeister/alice-madness-returns-vr/releases).

## What this will be

Alice: Madness Returns runs on Unreal Engine 3, so this project starts from
the general shape of a UE3 VR conversion: locate the camera/projection
delivery, get stereo rendering with a per-eye view offset, then layer head
tracking and (eventually) motion-controlled combat on top. The real goal, as with all of our
projects, is the knowledge gained on the way there, written down and shared so
anyone can do the same for any game — see the
[engine dossier](../engine-research/)
and the cross-engine
[flat-to-VR library](https://github.com/TefMeister/flat-to-vr-cross-engine-research).

## What you will need

- Your own legitimate copy of **Alice: Madness Returns** (this mod contains
  **no** game files).
- A PC VR headset (target runtime to be decided — SteamVR/OpenXR, in line with
  our other projects).

## The folders for Alice: Madness Returns VR

Everything for this game lives in one repository, one folder per job — so you
always know where to look. You are in **`mod/`**.

| Folder | What lives here |
| --- | --- |
| **`mod/`** ← you are here | The mod itself — once code exists, it lands here. |
| [`dev-archive/`](../dev-archive/) | Full development history — snapshots, probes, dead ends, raw recon. |
| [`modding-notes/`](../modding-notes/) | Readable field notes / progress ledger. |
| [staging/alice-madness-returns-vr](https://github.com/TefMeister/staging/tree/main/alice-madness-returns-vr) 🔒 | **Private** — unverified WIP builds, cross-machine handoff. |
| [`engine-research/`](../engine-research/) | Distilled engine reference (dossier) + reusable VR RE playbook. |
| [`external-research/`](../external-research/) | Ongoing public-research leads, gathered separately from hands-on modding work. |

## Credits, scope, and legality

Non-commercial fan project; requires an owned copy; redistributes no original
assets. We credit everyone whose work this builds on — see
[`CREDITS.md`](CREDITS.md) — and we honour correction/removal requests from
rights holders promptly.

## Contributing & policy

See [CONTRIBUTING.md](CONTRIBUTING.md) — how we credit and link sources, our
**study-everything-public but write-our-own-code** rule (we copy no one else's
source code or files, any license or price), the terms for reusing our work
(free, with credit), and how to request a correction or removal.
