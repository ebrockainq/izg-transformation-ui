---
name: Release Checklist
about: Checklist for creating a new release
title: 'Release v[VERSION]'
labels: release
assignees: ''
---

## Release Information

**Version:** X.Y.Z
**Target Date:** YYYY-MM-DD
**Release Manager:** @username

## Pre-Release Checklist

- [ ] All features for this release are merged to `develop`
- [ ] All tests are passing on `develop`
- [ ] PR titles are meaningful and follow format: `IGDD-XXXX - Description`
- [ ] Version number decided (follows semantic versioning)
- [ ] Release notes reviewed (if this is a re-release)
- [ ] Team notified of upcoming release

## Dry Run

- [ ] Dry run executed successfully
- [ ] Release notes preview looks correct
- [ ] All validation checks passed
- [ ] No errors in workflow logs
- [ ] Version numbers confirmed

## Release Execution

- [ ] Actual release workflow triggered
- [ ] All workflow jobs completed successfully
- [ ] Release branch `release/X.Y.Z` created
- [ ] Merged to `main` branch
- [ ] Git tag `vX.Y.Z` created
- [ ] Docker images published to registries
- [ ] GitHub Release created
- [ ] `develop` branch updated to next version

## Post-Release Verification

- [ ] GitHub Release visible at `/releases/tag/vX.Y.Z`
- [ ] Docker images available:
  - [ ] `ghcr.io/izgateway/izg-transformation-ui:X.Y.Z`
  - [ ] `ghcr.io/izgateway/izg-transformation-ui:latest`
  - [ ] AWS ECR images published
- [ ] `main` branch is at version X.Y.Z
- [ ] `develop` branch is at next version
- [ ] `RELEASE_NOTES.md` updated
- [ ] No workflow errors or warnings

## Communication

- [ ] Release announced to team
- [ ] Jira tickets updated (if applicable)
- [ ] Stakeholders notified
- [ ] Documentation updated (if needed)

## Issues Encountered

<!-- Document any issues that occurred during the release process -->

## Notes

<!-- Any additional notes about this release -->

---

**Workflow Link:** [Create Release Branch](../../actions/workflows/create-release-branch.yml)
**Documentation:** [RELEASING.md](../../RELEASING.md)
**Quick Reference:** [RELEASE_QUICK_REFERENCE.md](../../RELEASE_QUICK_REFERENCE.md)
