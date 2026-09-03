# Site map

The wiki in reading order, written for the day this repository goes public
and these pages become the GitHub wiki. Three doors in: get started, install,
or develop. Everything else hangs off one of those.

## Getting started

The doorway. What Hearth is, what your machine needs, and the three steps to
a running house.

- [Getting started](getting-started)

## Installing

The guided walkthrough of the install: the scan, the plan, the download, and
Sulivan's first spoken line. Platform detail sits underneath it.

- [Installing Hearth](installing), the walkthrough for both platforms
- [Installing on macOS](install-macos), the full macOS step-by-step with
  troubleshooting
- Installing on Windows: planned; [Hearth on Windows](windows)
  covers what the app does until the guide is written
- [Updating an install](updates)

## The apps

One page per platform, for someone meeting Hearth cold.

- [Hearth on Windows](windows)
- [Hearth on macOS](macos)
- [Hearth on iOS](ios)
- [Hearth on Android](android)
- [Hearth on Apple Vision Pro](visionos)

## Using Hearth

The ideas the product is built around, and the first hour with it.

- [First run](first-run), the voice test, the persona interview, the
  handover, and the second brain
- [Personas](personas)
- [The persona face](persona-face)
- [The second brain](second-brain)
- [Voice](voice)
- [Apps and extensions](apps-and-extensions)

## Developing

For people who want to change Hearth rather than just run it.

- [Developing on Hearth](developing), the repository map and the two
  build loops
- [The card forge](card-forge), how the card library grows

## Under the hood

The engineering record. These stay in the repo wiki; whether they join the
public GitHub wiki or remain repo-only is decided when the repo opens.

- [Component catalog](component-catalog)
- [Native runtime](native-runtime)
- [Build pipeline](build-pipeline)
- [Packaging options](packaging-options)
- [Portability ledger](portability-ledger)
- [Voice engine](voice-engine)

## Not part of the public wiki

`raw/` holds staged sources and decommissioned documents: the research
that fed the packaging decision, the Apple migration records, and the
macOS status notes. Canonical articles name them in `sources` frontmatter
but never link to them, and they do not ship to the GitHub wiki.

## Planned pages

1. **Installing on Windows.** The macOS article is the shape; the numbers
   and the CUDA voice build are what differ.
2. **Pairing.** A short page on connecting a phone to a house, once the
   phone's code-entry screen and the desktop's pairing panel both exist.
