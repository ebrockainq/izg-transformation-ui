# Release Automation Quick Reference

## Quick Start

### Test a Release (Dry Run)

1. Go to Actions → "Create Release Branch"
2. Run workflow:
   - Branch: `develop`
   - Version: `X.Y.Z` (e.g., `0.11.0`)
   - Dry run: ✅ **true**
3. Review the output

### Create a Release

1. After dry run looks good
2. Run workflow again:
   - Branch: `develop`
   - Version: `X.Y.Z`
   - Dry run: ❌ **false**
3. Wait for completion

## What Happens Automatically

```
develop branch
    ↓
[Validation & Tests]
    ↓
release/X.Y.Z branch created
    ↓
RELEASE_NOTES.md generated from PRs
    ↓
package.json version updated
    ↓
Built & tested
    ↓
Merged to main → Tagged vX.Y.Z
    ↓
Docker images pushed
    ↓
GitHub Release created
    ↓
Merged back to develop (bumped to next version)
```

## Key Features

✅ **Validates** version format, branch, existing releases  
✅ **Generates** release notes from PR titles automatically  
✅ **Tests** code quality and unit tests  
✅ **Builds** Docker images with proper tags  
✅ **Creates** GitHub Release with notes  
✅ **Manages** branches following GitFlow  
✅ **Updates** develop with next version  
✅ **Dry run** mode to test safely

## Validation Checklist

Before releasing, ensure:

- [ ] All features merged to `develop`
- [ ] All tests passing
- [ ] PR titles are meaningful (used in release notes)
- [ ] Version number decided (X.Y.Z format)
- [ ] Dry run executed and reviewed

## PR Title Format

Good examples:

- ✅ `IGDD-1234 - Add user authentication`
- ✅ `IGDD-5678 - Fix pipeline execution bug`
- ✅ `IGDD-9012 - Update dependencies`

Bad examples:

- ❌ `fix bug`
- ❌ `updates`
- ❌ `WIP: testing`

## Common Issues

| Issue                           | Solution                                          |
| ------------------------------- | ------------------------------------------------- |
| "Release branch already exists" | Check if release in progress or delete old branch |
| "Tag already exists"            | This version was released; use next version       |
| "Must run from develop"         | Switch to develop branch in workflow selector     |
| "Tests failing"                 | Fix tests on develop first                        |
| "PR titles unclear"             | Edit PR titles in GitHub, run again               |

## Dry Run Output Example

```
🔍 DRY RUN COMPLETE - No changes were made

The following actions would have been performed:
  1. ✓ Validated prerequisites
  2. ✓ Ran code quality checks and tests
  3. ✓ Created release branch: release/0.11.0
  4. ✓ Generated release notes from merged PRs
  5. ✓ Updated package.json to version 0.11.0
  6. ✓ Built and tested the application
  7. ✓ Merged to main branch
  8. ✓ Created tag: v0.11.0
  9. ✓ Built and pushed Docker images
  10. ✓ Created GitHub Release
  11. ✓ Updated develop to version 0.11.1
```

## Version Numbering

Follow [Semantic Versioning](https://semver.org/):

- **X**.Y.Z - Major (breaking changes)
- X.**Y**.Z - Minor (new features, backwards compatible)
- X.Y.**Z** - Patch (bug fixes)

Examples:

- `0.10.4` → `0.11.0` (new features)
- `0.11.0` → `0.11.1` (bug fix)
- `0.11.5` → `1.0.0` (major release)

## Docker Images Published

Each release publishes to:

- `ghcr.io/izgateway/izg-transformation-ui:X.Y.Z`
- `ghcr.io/izgateway/izg-transformation-ui:latest`
- `(AWS ECR)/izg-transformation-ui:X.Y.Z`
- `(AWS ECR)/izg-transformation-ui:latest`

## Post-Release Verification

After release completes:

- [ ] GitHub Release created at `/releases/tag/vX.Y.Z`
- [ ] Docker images available in registries
- [ ] `main` branch at version X.Y.Z
- [ ] `develop` branch bumped to next version
- [ ] `RELEASE_NOTES.md` updated
- [ ] Tag `vX.Y.Z` exists

## Need More Details?

See [RELEASING.md](./RELEASING.md) for comprehensive documentation.
