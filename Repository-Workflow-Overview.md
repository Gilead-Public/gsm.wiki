# Overview

The core branches that are used in this repository are:
- `dev` contains the development version of the package
- `main` Production version of the package 
- `fix` branches are used to develop new functionality in the package. See the Development Workflow section below for more details. 
- `release` branches are used conduct regression testing and finalize QC documentation for a release. See the Release Workflow Section for more details.

# Development Workflow 

All package development takes place by addressing issues in `fix` branches. Each fix- branch should be linked to one or more GitHub issues, which should be referenced in the branch name. For example, `fix-111` fixes issue #111. QC tasks including documentation, testing and Qualification will also use fix- branches and associated issues. 

## `fix` branch workflow

- Create issue(s) defining addition(s)
    - Assign issue to developer(s)
- Developer codes `fix-` branch with new feature development
- Developer creates PR into `dev` and does the following
    - Assign PR to self
    - Requests review(s)
    - Assign milestone
    - Link to associated issue(s)
    - Fill out Risk Assessment including needed steps for Risk Mitigation
- Before merge, the PR must have the following: 
    - Code reviewer marks PR Approved
    - GitHub checks all passing
    - All Risk Mitigation steps should be complete or have issues filed for future work. 
- Branch is merged to dev

# Release Workflow
`release` branches should be branched off dev once all feature development, QC, and qualification is done. The branch should be named after the version being released (e.g. `release-v1.2.0`. If multiple release branches are needed add the release candidate number (e.g. `release-v1.2.0-rc3` would be the third attempt). 

## `release` branch workflow

1. Branch from dev to create a new `release-vx.y.z-rc1` branch. 
2. Update version in new branch. Use Semantic Versioning (TODO Add link)
3. Create PR from `release` to `main` using "Release PR Template"
4. Assign Reviewer(s) for Quality and QC  

# Risk Assessment and QC 


---

- QC Checklists completed in release (or adhoc in discussions)


Releases are done when a new version of the package and all associated QC steps are complete. Releases will need to be both tested through unit tests and qualified through qualification testing to ensure that the package is functioning as intended.  More on qualification can be found in the qualification section of the Wiki.  A release Pull Request template is available for PRs from the release- branch to main for a release.  To use the [release PR template](https://github.com/Gilead-BioStats/gsm/blob/dev/.github/PULL_REQUEST_TEMPLATE/release.md) add `?template=release.md` to the end of your browser URL when creating the release PR and it will change from the default template to the release template.  Outlined below is the release process.
