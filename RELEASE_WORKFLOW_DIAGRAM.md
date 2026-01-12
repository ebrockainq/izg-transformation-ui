# Release Workflow Diagram

## High-Level Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    RELEASE WORKFLOW START                        │
│                  (Triggered from develop branch)                 │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   VALIDATE PREREQUISITES                         │
│  • Version format (X.Y.Z)                                       │
│  • Running from develop branch                                   │
│  • No existing release branch                                   │
│  • No existing tag                                              │
│  • Calculate next dev version                                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   CODE QUALITY & TESTS                           │
│  • npm ci (install dependencies)                                │
│  • npm run code-quality-check (linting)                         │
│  • npm run test (unit tests)                                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│              CREATE RELEASE BRANCH (if not dry-run)              │
│  • git checkout -b release/X.Y.Z                                │
│  • git push origin release/X.Y.Z                                │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GENERATE RELEASE NOTES                         │
│  • Find last release tag                                        │
│  • Get all merged PRs since last tag                            │
│  • Extract PR titles                                            │
│  • Generate RELEASE_NOTES.md                                    │
│  • Update package.json version                                  │
│  • Commit changes (if not dry-run)                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   BUILD & TEST RELEASE                           │
│  • npm ci                                                       │
│  • npm run build                                                │
│  • npm run test                                                 │
│  • docker build (test build)                                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │                 │
              DRY RUN?                │
                    │                 │
           YES ◄────┴────► NO         │
            │                │        │
            ▼                ▼        │
    ┌───────────┐    ┌──────────────────────────┐
    │ SIMULATE  │    │ MERGE TO MAIN & TAG      │
    │           │    │  • git checkout main     │
    │ Display   │    │  • git merge release/    │
    │ what      │    │  • git tag vX.Y.Z        │
    │ would     │    │  • git push              │
    │ happen    │    └──────────┬───────────────┘
    │           │               │
    └─────┬─────┘               ▼
          │         ┌──────────────────────────┐
          │         │ BUILD & PUSH DOCKER      │
          │         │  • Login to GHCR         │
          │         │  • Login to AWS ECR      │
          │         │  • Build image           │
          │         │  • Push to registries    │
          │         │    - ghcr.io/...         │
          │         │    - ECR/...             │
          │         └──────────┬───────────────┘
          │                    │
          │                    ▼
          │         ┌──────────────────────────┐
          │         │ CREATE GITHUB RELEASE    │
          │         │  • Tag: vX.Y.Z           │
          │         │  • Notes from            │
          │         │    RELEASE_NOTES.md      │
          │         └──────────┬───────────────┘
          │                    │
          │                    ▼
          │         ┌──────────────────────────┐
          │         │ UPDATE DEVELOP BRANCH    │
          │         │  • Merge release/ back   │
          │         │  • Bump to next version  │
          │         │  • git push              │
          │         └──────────┬───────────────┘
          │                    │
          └────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        SUMMARY                                   │
│  DRY RUN: Show what would have been done                        │
│  ACTUAL:  Display success and release links                     │
└─────────────────────────────────────────────────────────────────┘
```

## Git Branch Flow

```
                    develop
                       │
                       │ (create release branch)
                       ├──────────────────► release/X.Y.Z
                       │                          │
                       │                          │ (update RELEASE_NOTES.md)
                       │                          │ (update package.json)
                       │                          │
                       │                          │ (merge to main)
                       │                          ├──────────► main
                       │                          │               │
                       │                          │               │ (tag vX.Y.Z)
                       │                          │               ● vX.Y.Z
                       │                          │               │
                       │ (merge back + bump)      │               │
                       ◄──────────────────────────┘               │
                       │                                          │
                       │ (now at next version)                    │
                       ●                                          │
                 vX.Y.Z+1-dev                              (production)
```

## Parallel Jobs Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                      validate-prerequisites                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      code-quality-check                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     create-release-branch                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     generate-release-notes                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     build-and-test-release                       │
└────────────────────┬────────────────────────────────────────────┘
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
┌────────────────────┐  ┌─────────────────────┐
│ ACTUAL RELEASE     │  │ DRY RUN SIMULATION  │
│                    │  │                     │
│ merge-to-main      │  │ simulate-merge      │
│        │           │  │        │            │
│        ▼           │  │        ▼            │
│ build-push-image   │  │ simulate-docker     │
│        │           │  │        │            │
│        ▼           │  │        ▼            │
│ create-release     │  │ simulate-release    │
│        │           │  │        │            │
│        ▼           │  │        ▼            │
│ update-develop     │  │ simulate-develop    │
│        │           │  │        │            │
│        ▼           │  │        ▼            │
│ release-summary    │  │ dry-run-summary     │
└────────────────────┘  └─────────────────────┘
```

## State Transitions

```
Developer Ready to Release
         │
         ▼
Run Workflow (dry-run=true)
         │
         ├─► Validation Fails ──► Fix Issues ──┐
         │                                     │
         ▼                                     │
    Tests Pass?                                │
         │                                     │
         ├─► No ──► Fix Tests ─────────────────┘
         │
         ▼
    Review Output
         │
         ├─► Issues Found ──► Fix & Re-run ────┘
         │
         ▼
Run Workflow (dry-run=false)
         │
         ▼
   Release Created
         │
         ├─► Merged to main (vX.Y.Z)
         │
         ├─► Docker Images Published
         │
         ├─► GitHub Release Created
         │
         └─► Develop Updated (vX.Y.Z+1)
```

## Decision Points

```
┌──────────────────┐
│ Is dry-run=true? │
└────────┬─────────┘
         │
    ┌────┴────┐
    │         │
   YES       NO
    │         │
    │         └──► Execute actual operations
    │              • Create branches
    │              • Commit changes
    │              • Push images
    │              • Create releases
    │
    └──────────► Simulate operations
                 • Show what would happen
                 • Generate previews
                 • No actual changes
```

## Docker Image Tagging

```
Release v0.11.0
        │
        ├──► ghcr.io/izgateway/izg-transformation-ui:0.11.0
        │
        ├──► ghcr.io/izgateway/izg-transformation-ui:latest
        │
        ├──► (AWS ECR)/izg-transformation-ui:0.11.0
        │
        └──► (AWS ECR)/izg-transformation-ui:latest
```

## Version Progression Example

```
Current State:
  develop: 0.10.4
  main:    0.10.3
  latest tag: v0.10.3

Release 0.10.4:
  1. Create release/0.10.4 from develop
  2. Merge to main → v0.10.4 tag
  3. Update develop to 0.10.5

Result:
  develop: 0.10.5
  main:    0.10.4
  latest tag: v0.10.4
```

## Error Handling Flow

```
┌────────────────┐
│ Workflow Step  │
└───────┬────────┘
        │
        ▼
    ┌───────┐
    │Success│
    └───┬───┘
        │
        ▼
  Next Step

        OR

    ┌───────┐
    │ Fail  │
    └───┬───┘
        │
        ▼
  ┌──────────────────┐
  │ Workflow Stops   │
  │ Error Logged     │
  │ No Changes Made  │
  │ (if dry-run)     │
  └──────────────────┘
```

---

**Legend:**

- `│ ▼ ┌ └ ┐ ┘ ├ ┤ ┬ ┴` - Flow connectors
- `●` - Tag point
- `◄ ►` - Merge direction
- DRY RUN - Simulation mode (no actual changes)
- ACTUAL RELEASE - Real operations performed
