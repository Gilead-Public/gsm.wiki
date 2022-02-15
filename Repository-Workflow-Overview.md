# Overview

The core branches that are used in this repository are:
- `dev` contains the development version of the package
- `main` Production version of the package 
- `fix` branches are used to develop new functionality in the package. See the Development Workflow section below for more details. 
- `release` branches are used conduct regression testing and finalize QC documentation for a release. See the Release Workflow Section for more details.

# Development Process

All package development takes place by addressing issues in `fix` branches. Each `fix` branch should be linked to one or more GitHub issues, which should be referenced in the branch name. For example, `fix-111` addresses issue #111. QC tasks including documentation, testing and Qualification may also use `fix` branches and associated issues. 

## `fix` Branch Workflow

1. Create issue(s) defining addition(s)
    - Assign issue to developer(s)
    - Assign Milestone
2. Developer codes `fix` branch with new feature development
3. Developer creates PR into `dev` using the default PR template and does the following
    - Assign PR to self
    - Requests review(s)
    - Assign milestone
    - Link to associated issue(s)
    - Fill out Risk Assessment Template (See Risk Assessment section below for details)
4. Before merge, the PR must have the following: 
    - PR Approved by code reviewers
    - GitHub checks all passing
    - All Risk Mitigation steps should be addressed. Updates can be included in the PR or issues can be filed for future work. 
5. Branch is merged to `dev`

# Release Process

A release is initiated when all feature development, QC, and qualification is done for a set of functionality. The primary objective of the Release Workflow is to conduct regression testing and finalize all QC documentation for a release. More details are provided in the workflow below.

## `release` Branch Workflow

1. Release Owner creates branch from `dev` to create a new `release` branch. 
   - The branch should be named after the version being released (e.g. `release-v1.2.0`) using [semantic versioning](https://semver.org/).
2. Release Owner updates the version in new branch and pushes commit. The branch should be named after the version being released (e.g. `release-v1.2.0`)
3. Release Owner creates PR from `release` to `main` 
    - Use the [release PR template](https://github.com/Gilead-BioStats/gsm/blob/dev/.github/PULL_REQUEST_TEMPLATE/release.md) by adding `?template=release.md` to the URL when creating the PR.
   - Assign PR to self
   - Requests QC review(s)
   - Assign milestone
   - Complete Risk Assessments for each Assessment/Feature added using PR Template
   - Create Comments with QC checklist for each selected Assessment/Feature 
4. QC Reviewer(s) conducts review
   - Complete all QC checklists in PR
   - Complete all items in Release Checklist
5. QC Reviewer(s) Mark PR approved or requests changes. If changes are needed, 
   - Reviewer should file issues and team should follow standard dev process using `fix` branches. 
   - Once issues are resolved and merged to `dev`, Release Owner can merge `dev` in to the `release` branch and re-request review. 
   - If needed, PR can be closed, and a new release PR can be created with a release candidate added to the branch name (e.g. `release-v1.2.0-RC2`) 
6. Once PR is approved, Release Owner merges the PR and creates the GitHub release. 