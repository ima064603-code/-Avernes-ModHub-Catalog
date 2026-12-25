# Avernes Mod Hub Catalog

Public metadata repository for Avernes Launcher Mod Hub.

This repository contains catalog metadata only. Mod archives are hosted by their authors or trusted distribution platforms; this repository does not mirror mod binaries.

## Catalog format

- `catalog/v1/index.json` is the catalog entry point.
- Entries must identify the game edition and exact supported build.
- Every release must provide a publisher/source page, direct download URL, archive size, SHA-256, package manifest, dependencies and declared conflicts.
- An absent compatibility declaration means **unknown**, never compatible.
- An empty catalog is intentional until individual packages have been reviewed.

## Trust model

HTTPS and SHA-256 detect transport errors and accidental tampering, but SHA-256 alone does not authenticate the publisher. Production clients must verify a detached signature over the exact catalog bytes using a public key pinned in the launcher. Signing keys must never be stored in this repository.

## Safety

No executable is run by the launcher during installation. Package paths are validated against the selected GTA V directory. Installations are journaled and reversible. Unknown package layouts and unresolved conflicts must block installation or require explicit review.
