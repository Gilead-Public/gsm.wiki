# Overview

The core branches that are used in this repository are:
- `main`: Branch that contains the production version of the package.
- `release`: Branches that are used conduct regression testing and finalize QC documentation for a release. See the [Release Process Section](#release-process) for more details.
- `dev`: Branch that contains the development version of the package.
- `fix`: Branches that are used to develop new functionality in the package. See the [Development Process](#development-process) section below for more details. 

# Development Process

All package development takes place by addressing issues in `fix` branches. Each `fix` branch should be linked to one or more GitHub issues, which should be referenced in the branch name. For example, `fix-111` addresses issue #111. Tasks related to documentation, testing and/or qualification may also use `fix` branches and associated issues. 

## `fix` Branch Workflow

1. Create issue(s) defining addition(s)
    - Select the appropriate template to use, one of: `Bugfix`, `Feature Issue`, or `QC Issue`
    - Assign issue to developer(s)
    - Assign Milestone
2. Developer codes `fix` branch with updates to code
3. Developer creates PR into `dev` using the default PR template and does the following
    - Assign PR to self
    - Requests review(s)
    - Assign milestone
    - Link to associated issue(s)
4. Before merge, the PR must have the following: 
    - PR Approved by code reviewers
    - GitHub checks all passing
5. Branch is merged to `dev`

# Release Process

A release is initiated when all feature development, QC, and qualification is done for a set of functionality. The primary objective of the Release Workflow is to conduct regression testing and finalize all QC documentation for a release. More details are provided in the workflow below.

## `release` Branch Workflow

1. Release Owner creates branch from `dev` to create a new `release` branch. 
   - The branch should be named after the version being released (e.g. `release-v1.2.0`) using [semantic versioning](https://semver.org/).
2. Release Owner updates the version in new branch and pushes commit. The branch should be named after the version being released (e.g. `release-v1.2.0`)
3. Release Owner creates PR from `release` to `main` 
    - Use the [release PR template](https://github.com/Gilead-BioStats/gsm/blob/dev/.github/PULL_REQUEST_TEMPLATE/release.md) by adding `?template=release.md` to the URL when creating the PR (Or, click the link, click `raw`, and copy/paste the markdown into the PR.)
   - Assign PR to self
   - Requests QC review(s)
   - Assign milestone
   - Complete Risk Assessments for each Assessment/Feature added using PR Template
   - Create Comments in the PR with a unique QC checklist for each selected Assessment/Feature. ([Example for v0.1.0](https://github.com/Gilead-BioStats/gsm/pull/194))
4. QC Reviewer(s) conducts review
   - Complete all QC checklists in PR
   - Complete all items in Release Checklist
5. QC Reviewer(s) Mark PR approved or requests changes. If changes are needed, 
   - Reviewer should file issues and team should follow standard dev process using `fix` branches. 
   - Once issues are resolved and merged to `dev`, Release Owner can merge `dev` in to the `release` branch and re-request review. 
   - If needed, PR can be closed, and a new release PR can be created with a release candidate added to the branch name (e.g. `release-v1.2.0-RC2`) 
6. Once PR is approved, Release Owner merges the PR and creates the GitHub release. 