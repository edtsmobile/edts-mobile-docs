# Rules for edts-mobile-docs

These rules are for AI agents and for people. They say what belongs in this
repo and how to change it.

## 1. What belongs here

A doc belongs here when it is not about the code of one repo: a backend API
contract, a user journey, or a TRD. A doc about one repo's code stays in that
repo.

This holds for every Product, whatever its clients are. A Product with
several clients (Android app, iOS app, SDK) keeps one copy that all of them
use. A Product with one client (for example an Android-only app or SDK)
still keeps its TRDs, service contracts, and journeys here.

| Here, in `docs/<product>/` | In the app or SDK repo |
|---|---|
| `services/<service>.md`: backend API contract, one doc per backend service or API domain | `AGENTS.md`, `CLAUDE.md` |
| `journeys/<flow>.md`: user journey, with the screen and step names users see | `docs/ARCHITECTURE.md`, `docs/STATUS.md` |
| `plans/<parent-ticket-id>/`: TRDs | `docs/modules/`, `docs/flows/sequence/`, `docs/services/sdk/` |
| `README.md`: index of the Product's docs | KDoc and DocC comments |

- Never put repo-specific docs here: no module docs, no class names as the
  subject of a doc, no sequence flows of one repo's code.
- Name a service doc after the backend service or API domain (for example
  `redeem`, `voucher`), not after a client class such as `RedeemService` or
  `RedeemApi`.

## 2. Products

- The folder name of a Product is the `Product:` line in the app repo's
  `AGENTS.md`: lowercase kebab-case.
- Products today and their clients:

  | Product | Clients |
  |---|---|
  | `poinku` | Android app, iOS app, Android SDK, iOS SDK |
  | `klikindomaret` | Android app, iOS app |
  | `indopaket` | Android app |
  | `desklab` | Android app, iOS app |
  | `planogram` | Android SDK |
  | `feature-flag` | Android SDK, iOS SDK |

- A Product's apps and SDKs share one folder. They call the same backend, so
  they share service docs and journeys. Do not make a separate folder for a
  Product's SDK.
- A new Product needs its folder and its `README.md` in a PR of their own
  before any doc goes into it.
- An SDK Product (for example `feature-flag`) has its own folder. A Product
  that uses the SDK links to the SDK's docs; it does not copy them.

## 3. One doc per subject

- Before you write a doc, search for an existing one. The other platform may
  have written it. Update that doc; never add a second copy.
- When clients differ, keep one doc and mark the steps that differ with the
  client. Use `Android:` and `iOS:` when the Product has one app per
  platform. When it also has an SDK, name the client: `Android app:`,
  `iOS app:`, `Android SDK:`, `iOS SDK:`.
- Add every new or renamed doc to `docs/<product>/README.md`.

## 4. Links from app repos

App repos link to docs here with this URL form:

```
https://github.com/edtsmobile/edts-mobile-docs/blob/main/docs/<product>/<services|journeys>/<name>.md
```

Renaming or moving a doc breaks those links. Avoid it. If you must rename,
fix the links in the app repos in the same change set, and list those PRs in
this PR.

## 5. No secrets

No tokens, keys, passwords, real hostnames, or user data. Name the config key
that holds the value instead (for example `BASE_URL_POINKU`).

## 6. TRDs

- One folder per parent ticket: `docs/<product>/plans/<parent-ticket-id>/`.
  Keep the ticket ID exactly as written in the ticket tracker.
- Files:
  - `TRD-Architecture.md`: shared by both platforms.
  - `TRD-Implementation-android.md` and `TRD-Implementation-ios.md`: one per
    platform that has work. An Android-only Product has no iOS file. When a
    Product has an app and an SDK on the same platform, the file says which
    repo each change goes to.
  - `TRD-Testing.md`: Tier A only.
- TRD prose may be in Indonesian or English. Code, identifiers, and headings
  stay as in the template.
- Add the TRD folder to the Plans section of `docs/<product>/README.md`.

## 7. Branches, commits, PRs

- Branch from `main`. Keep branches short-lived.
  - `docs/<product>-<topic>` for shared docs
  - `trd/<parent-ticket-id>` for TRDs
  - `chore/<topic>` for repo upkeep
- Commit subject: conventional commits, all lowercase,
  `type(scope): message`. The scope is the Product, for example
  `docs(poinku): add redeem service contract`.
- Every change goes to `main` through a PR with one approval. Never push to
  `main` directly.
- Agents may open Draft PRs. A person marks them ready for review.
- Fill in the PR template checklist.

## 8. Language

Repo files (this file, READMEs, the PR template) are in English. Doc content
may be in Indonesian or English.
