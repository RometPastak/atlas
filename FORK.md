# About this fork

**Atlas** is RometPastak's personal assistant, built on a fork of [EricTechPro/jarvis](https://github.com/EricTechPro/jarvis) at commit `af7465f` (2026-11-29), which is itself a modified version of [Roamies](https://github.com/KenKaiii/Roamies) by Ken Kai. Licensed AGPL-3.0 like the original. Copyright in the original work stays with its authors.

Modified by RometPastak, starting 2026-11-29. What changed and why is in [docs/atlas/ATLAS.md](docs/atlas/ATLAS.md); the security review that the changes answer is in [docs/atlas/SECURITY-REVIEW.md](docs/atlas/SECURITY-REVIEW.md).

## Updates from the original

`upstream` is a fetch-only remote (push disabled). Nothing from the original arrives until it has been read:

```
git fetch upstream
git log --oneline main..upstream/main
git diff main...upstream/main
```

Merge only what you have read. Never use GitHub's "Sync fork → Discard commits".

## Building

Build from source only. Do not use `get.sh` / `get.ps1`: they install the latest unsigned release without any integrity check and strip macOS quarantine. Install npm dependencies with `npm ci --ignore-scripts`.
