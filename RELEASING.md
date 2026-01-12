# Release Process

This document describes the automated release process for the IZG Transformation UI.

## Overview

The release process is fully automated through a GitHub Actions workflow that handles:

- Release branch creation
- Release notes generation from PR titles
- Version management
- Docker image building and publishing
- GitHub Release creation
- Branch management and cleanup

## Prerequisites

Before initiating a release:

1. **Ensure all changes are merged to `develop`**

   - All features and fixes for the release must be merged
   - All tests must be passing

2. **Clean up PR titles**

   - PR titles should follow the format: `IGDD-XXXX - Description of change`
   - These titles become the release notes, so make them meaningful

3. **Verify current version**
   - Check `package.json` for the current version
   - Decide on the next version number (follow [Semantic Versioning](https://semver.org/))

## Running a Release

### Step 1: Navigate to GitHub Actions

1. Go to the repository on GitHub
2. Click on the "Actions" tab
3. Select "Create Release Branch" workflow from the left sidebar

### Step 2: Configure Release Parameters

Click "Run workflow" and fill in the parameters:

- **Use workflow from**: Select `develop` (required)
- **Version to release**: Enter the version number (e.g., `0.11.0`)
  - Must follow X.Y.Z format
  - Must not already exist as a tag or release branch
- **Next development version**: (Optional) Enter the next dev version
  - Leave empty to auto-increment patch version
  - Example: If releasing 0.11.0, next version will be 0.11.1
- **Is this a dry run?**: Check this box to test without making changes
  - **Highly recommended for first-time releases!**
  - Shows exactly what would happen without creating branches/tags/releases

### Step 3: Review Dry Run (Recommended)

Before performing the actual release:

1. Run with `dry-run` = `true`
2. Review the workflow output to see:

   - What release notes would be generated
   - What branches/tags would be created
   - What Docker images would be built
   - What changes would be committed

3. Verify the release notes look correct
   - Check that all important PRs are included
   - Ensure PR titles are meaningful

### Step 4: Execute the Release

Once you've verified the dry run:

1. Run the workflow again with `dry-run` = `false`
2. Monitor the workflow progress
3. The workflow will automatically:
   - ✅ Validate prerequisites
   - ✅ Run tests and linting
   - ✅ Create release branch `release/X.Y.Z`
   - ✅ Generate and commit release notes
   - ✅ Update version in package.json
   - ✅ Build and test the application
   - ✅ Merge to `main` branch
   - ✅ Create Git tag `vX.Y.Z`
   - ✅ Build and push Docker images
   - ✅ Create GitHub Release with notes
   - ✅ Merge back to `develop` and bump version

## What Gets Automated

### 1. Version Management

- Updates `package.json` with release version
- Automatically calculates next development version
- Bumps `develop` branch after release

### 2. Release Notes

- Automatically generated from merged PR titles
- Added to `RELEASE_NOTES.md`
- Used in GitHub Release description
- Format: Each PR becomes a bullet point with PR number link

### 3. Branch Management

- Creates `release/X.Y.Z` branch
- Merges to `main` branch
- Merges back to `develop`
- Follows GitFlow workflow

### 4. Docker Images

- Builds Docker image from release
- Tags with version number and `latest`
- Pushes to:
  - GitHub Container Registry (ghcr.io)
  - AWS ECR

### 5. GitHub Release

- Creates a formal GitHub Release
- Uses release notes from `RELEASE_NOTES.md`
- Attached to the version tag

## Dry Run Mode

The dry run mode is designed to let you test the entire release process without:

- Creating any branches
- Creating any tags
- Pushing any Docker images
- Creating any GitHub Releases
- Committing any changes

**What dry run DOES do:**

- ✅ Validates all prerequisites
- ✅ Runs tests and linting
- ✅ Generates release notes (shows you what they'd be)
- ✅ Builds the application locally
- ✅ Shows all steps that would be performed

**Use dry run to:**

- Test your release process
- Preview release notes before publishing
- Verify version numbers
- Ensure tests pass
- Practice the release workflow

## Validation Checks

The workflow performs several validation checks:

1. **Version Format**: Must be X.Y.Z (e.g., 0.11.0)
2. **Branch Requirement**: Must run from `develop` branch
3. **No Existing Branch**: Release branch must not already exist
4. **No Existing Tag**: Version tag must not already exist
5. **Tests Pass**: All unit tests must pass
6. **Linting**: Code quality checks must pass
7. **Build Success**: Application must build successfully

If any check fails, the release is aborted.

## Troubleshooting

### Release branch already exists

- Someone may have started a release already
- Check if the branch can be deleted or if release should be completed
- Use `git branch -r | grep release/` to see existing release branches

### Tag already exists

- This version has already been released
- Increment the version number
- Or delete the tag if it was created in error (use caution!)

### Tests failing

- Fix the tests on `develop` branch
- Merge the fixes
- Try the release again

### Docker push fails

- Check AWS credentials are configured in repository secrets
- Verify GITHUB_TOKEN permissions
- Check AWS ECR repository exists

### Release notes look wrong

- This means PR titles need improvement
- Cancel the release
- Update PR titles in GitHub (you can edit them after merge)
- Run the release again

## Best Practices

1. **Always run a dry run first**

   - Especially if you haven't released in a while
   - Helps catch issues early

2. **Write good PR titles**

   - Include Jira ticket number (IGDD-XXXX)
   - Write a clear description
   - Think: "Will this make sense in release notes?"

3. **Release regularly**

   - Smaller, frequent releases are easier to manage
   - Easier to generate meaningful release notes
   - Reduces risk

4. **Follow semantic versioning**

   - MAJOR.MINOR.PATCH (e.g., 0.11.0)
   - MAJOR: Breaking changes
   - MINOR: New features (backwards compatible)
   - PATCH: Bug fixes

5. **Verify after release**
   - Check the GitHub Release was created
   - Verify Docker images were pushed
   - Confirm `develop` was updated with next version

## Example Workflow

```bash
# 1. Dry run to preview
Version: 0.11.0
Next version: (leave empty for 0.11.1)
Dry run: ✅ true

# Review output, check release notes

# 2. Actual release
Version: 0.11.0
Next version: (leave empty)
Dry run: ❌ false

# 3. Monitor workflow
# Wait for all jobs to complete

# 4. Verify
# Check GitHub Releases page
# Verify Docker images in registries
# Confirm develop branch is at 0.11.1
```

## Post-Release

After a successful release:

1. **Announce the release**

   - Share the GitHub Release link with the team
   - Update any relevant documentation

2. **Monitor for issues**

   - Watch for any problems in production
   - Be ready to create a hotfix if needed

3. **Update project boards**
   - Close tickets associated with the release
   - Update Jira release status if applicable

## Hotfix Process

For urgent fixes to production:

1. Create a hotfix branch from `main`: `git checkout -b hotfix/X.Y.Z main`
2. Make the fix and test thoroughly
3. Manually merge to `main` and tag
4. Merge back to `develop`
5. Consider adding a hotfix variant to the GitHub Action (future enhancement)

## Questions or Issues?

If you encounter problems with the release process:

- Check the workflow logs in GitHub Actions
- Review this documentation
- Check for existing GitHub Issues
- Create a new issue with details about the problem
