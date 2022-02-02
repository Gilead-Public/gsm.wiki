# Branches
The core branches that are used in this repository are **dev** and **main**.  These branches hold the development and production versions of the repository.  Other branches may be created to develop features, fix bugs, implement qualification tests, or do other activities.  

## Branch Naming Conventions
All branches in the repository that are not the core branches should follow the following naming conventions.

### feature-
Feature branches are used to develop new features.  This includes the development of any new functionality in the package.  This can be anything from adding new functionality to an existing workflow or adding an entirely new assessment.

### fix-
Fix branches are used to implement any fixes that need to be addressed in the package.  These will normally be smaller than feature branches and should not add new functionality to the package.

### qualify-
Qualify branches are used to create the necessary elements for qualification of package functions and workflows.  This process is outlined the qualification section of the Wiki.  There should not be any functionality or fixes done in a qualify branch, if issues arise during qualification the issues should be fixed in a fix or feature branch and then merged into dev and finally into the qualify branch once complete.

### admin-
Any administrative tasks should be done on admin branches.  This could include adding repo documentation, github actions, etc. 

## Branch Flow
Branches will flow upwards from feature, fix, or qualify branches into dev, and then from dev into main.  Pull requests should be submitted and reviewed at each stage of this flow.  This flow should be followed whenever possible.   As a general guideline, all code that is merged into dev should be complete along with all documentation, unit testing, and styling per the repository guidelines.

# Pull Requests
Pull requests are used to merge branches.  For the feature, fix, and qualify branches pull requests will be done into the dev branch.  To update the main branch a pull request must be done from the dev branch and should follow the release guidelines below.  There are also a set of pull request templates to be used when merging from a feature, fix, or qualify branch into dev.  These outline the necessary steps involved to ensure code integrity and completion in this branch.  

# Releases
Releases are done when a new version of the package is finished and qualified.  This is at the discretion of the development team to decide what constitutes enough development for a release.  Releases will need to be both tested through unit tests and qualified through qualification testing to ensure that the package is functioning as intended.  More on qualification can be found in the qualification section of the Wiki.
