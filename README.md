# Backup

This repository is the preservation index for the earlier Aadhini / NiRa projects.

The original repositories are retained as Git submodules so their source trees and complete Git histories remain in their original repositories. No original repository is deleted or rewritten.

## Preserved projects

- [NiRa-Android](https://github.com/sivabalaeswar/NiRa-Android) — original Android/WebView companion, including the Freya avatar asset.
- [AaNira](https://github.com/sivabalaeswar/AaNira) — earlier Android client and integration work. The source repository remains private; its contents are not made public by this reference.
- [Aadhini-AI](https://github.com/sivabalaeswar/Aadhini-AI) — Aadhini platform architecture and documentation.

## Restore / clone

Use:

```bash
git clone --recurse-submodules https://github.com/sivabalaeswar/Backup.git
```

For private submodules, the authenticated GitHub account must have access.

## Important

A Git submodule records an exact commit reference; it does not copy the referenced repository's objects into this repository. The original repositories therefore remain the authoritative, history-preserving archives. Do not delete them.
