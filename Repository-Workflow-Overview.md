# Branches
The core branches that are used in this repository are **dev** and **main**.  These branches hold the development and production versions of the repository.  Other branches may be created to develop features, fix bugs, implement qualification tests, or do other activities.  

## Branch Naming Conventions
All branches in the repository that are not the core branches should follow the following naming conventions.

### fix-
fix- branches are used to implement any fixes or features that need to be addressed in the package.  These will be the main working branch set for addressing any issues that are logged.  Each fix- branch should be linked to one or more issues in the repository.  A main fix- branch can be established for creating a new feature centered around the issue that contains the new feature.  Qualification will also use fix- branches and should be linked to an issue that is created for code qualification.  There should not be any functionality or fixes done in a fix- branch used to qualify , if issues arise during qualification the issues should be fixed in a separate fix- branch linked to the issue.

### release-
release- branches are used to review documentation and make release specific updates.  release- branches should be branched off dev once all feature development, QC, and qualification is done.  More information on releases is present in the Releases section of this Wiki below.

## Development Workflow
Branches will flow upwards from fix- branches into dev, and then from dev into main.  Pull requests should be submitted and reviewed at each stage of this flow.  This flow should be followed whenever possible.   As a general guideline, all code that is merged into dev should be complete along with all documentation, unit testing, and styling per the repository guidelines.  When making a pull request from a fix- branch to dev the pull request template should be used.  This includes a risk assessment of the changes and provides the developer with the necessary checklists to complete all QC tasks.  Not all pull requests will need to complete this whole template and unused parts can be removed when making the pull request.  When developing code the following workflow should be followed.

- Create issue(s) defining addition(s)
    - Assign issue to developer(s)
- Developer codes fix- branch with new feature development
- Developer creates PR into dev and requests review(s)*
- Before merge, the PR must have the following: 
    - Code reviewer marks PR Approved
    - Relevant QC Checklists from PR template are completed. 
        - Risk Assessment
        - Documentation Checklist 
        - Unit Test Checklist
        - Qualification Checklist - Specs, test cases, and test code are created to qualify the new code 
    - GitHub checks all passing
    - PR/Issue Metadata complete 
        - PR has Assignee + Milestone 
        - Linked Issues have Assignee + Milestone 
- Branch is merged to dev


# Pull Requests
Pull requests are used to merge branches.  For the fix- branches pull requests will be done into another fix- branch or the dev branch.  To update the main branch a pull request must be done from the dev branch and should follow the release guidelines below.  There are also a set of pull request templates to be used when merging.  These outline the necessary steps involved to ensure code integrity and completion in this branch.  

# Releases
Releases are done when a new version of the package is finished and qualified.  This is at the discretion of the development team to decide what constitutes enough development for a release.  Releases will need to be both tested through unit tests and qualified through qualification testing to ensure that the package is functioning as intended.  More on qualification can be found in the qualification section of the Wiki.  A release Pull Request template is available for PRs from the release- branch to main for a release.  To use the [release PR template](https://github.com/Gilead-BioStats/gsm/blob/dev/.github/PULL_REQUEST_TEMPLATE/release.md) add `?template=release.md` to the end of your browser URL when creating the release PR and it will change from the default template to the release template.  Outlined below is the release process.

1. Branch from dev to create a new `release-vx.y.z` branch. 
2. Update version in new branch. Use Semantic Versioning (TODO Add link)
3. Create PR from `release` to `main` using "Release PR Template"
4. Assign Reviewer(s) for Quality and QC  
