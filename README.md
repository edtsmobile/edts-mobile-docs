# edts-mobile-docs

Shared documentation for EDTS mobile Products (apps and SDKs, Android and iOS), written for
engineers and AI agents.

A doc lives here when it is not about the code of one repo: a backend API
contract, a user journey, or a TRD. It is written once per Product, so every
client of the Product (Android app, iOS app, SDK) uses the same copy and no
two copies drift apart. A doc about one repo's code stays in that repo.

## What goes where

| Here, in `docs/<product>/` | In the app or SDK repo |
|---|---|
| `services/<service>.md`: backend API contract, one doc per backend service or API domain | `AGENTS.md`, `CLAUDE.md` |
| `journeys/<flow>.md`: user journey, with the screen and step names users see | `docs/ARCHITECTURE.md`, `docs/STATUS.md` |
| `plans/<parent-ticket-id>/`: TRDs (technical plans, one folder per parent ticket) | `docs/modules/`, `docs/flows/sequence/`, `docs/services/sdk/` |
| `README.md`: index of the Product's docs | KDoc and DocC comments |

## Layout

```
docs/
  <product>/
    README.md                 index: Services, Journeys, Plans
    services/<service>.md
    journeys/<flow>.md
    plans/<parent-ticket-id>/
      TRD-Architecture.md
      TRD-Implementation-android.md
      TRD-Implementation-ios.md
      TRD-Testing.md          Tier A only
```

Subfolders appear with their first doc.

## Products

| Product | Folder | Clients |
|---|---|---|
| Poinku | [docs/poinku](docs/poinku/README.md) | Android app, iOS app, Android SDK, iOS SDK |
| Klik Indomaret | [docs/klikindomaret](docs/klikindomaret/README.md) | Android app, iOS app |
| Indopaket | [docs/indopaket](docs/indopaket/README.md) | Android app |
| Desklab | [docs/desklab](docs/desklab/README.md) | Android app, iOS app |
| Planogram | [docs/planogram](docs/planogram/README.md) | Android SDK |
| Feature Flag | [docs/feature-flag](docs/feature-flag/README.md) | Android SDK, iOS SDK; used by other Products |

## How to contribute

1. Branch from `main`:
   - `docs/<product>-<topic>` for shared docs
   - `trd/<parent-ticket-id>` for TRDs
   - `chore/<topic>` for repo upkeep
2. Before you write a doc, check whether one exists already. The other
   platform may have written it. Update it; do not add a second copy.
3. Add every new or renamed doc to `docs/<product>/README.md`.
4. Open a PR to `main`. It needs one approval. Nobody pushes to `main`
   directly.

The full rules are in [AGENTS.md](AGENTS.md). Agents and people follow the
same rules.

## Clone

This repo uses SHA-256 object IDs. Use git 2.42 or later; older versions
cannot clone it.

```bash
git clone git@github.com:edtsmobile/edts-mobile-docs.git
```
