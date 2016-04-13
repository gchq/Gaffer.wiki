Copyright 2016 Crown Copyright

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## Contents
1. [Git branching model](#git-branching-model)
2. [Issue workflow](#issue-workflow)
3. [Releases](#releases)

## Git branching model
We have adopted the following branching strategy: [Git Branching Model](http://nvie.com/files/Git-branching-model.pdf)

## Issue workflow
* Assign yourself to the issue
* Create a new branch off develop using pattern: G[issue number]-[issue-title]
* Commit your changes prefixing your commit title with: gh-[issue-number] - [commit title]
* Check your changes
* Create a pull request to merge your branch into develop (and assign label pr:required to your issue)
* The pull request will be reviewed and following any changes and approval your branch will be merged in to develop
* Delete the branch
* Close the issue - add a comment saying it has been merged into develop

## Releases
* All issues included in the release should be marked with the relevant milestone
* Create a new branch from develop using pattern release-[version]
* Remove SNAPSHOT from version in pom files
* Tag the release using pattern gaffer2-[version]-RC1
 * `git tag gaffer2-[version]-RC1`
 * `git push --tags`
* Merge the release branch into develop and update the version in pom files on the develop branch to [next version]-SNAPSHOT
* Test the release
* Make any changes required by creating issues, branching off the release branch and creating pull requests.
* Tag the next RC
* When no further bugs create a pull request to merge the release branch into master
* Tag the release gaffer2-[version]
* Create a release in GitHub containing links to the resolved issues, similar to:

```
[0.3.2 issues resolved](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/issues?q=milestone%3Av0.3.2)

[0.3.2 issues with migration steps](https://github.com/GovernmentCommunicationsHeadquarters/Gaffer/issues?q=milestone%3Av0.3.2+label%3Amigration-required)
```

* We are currently investigating the use of the maven release plugin to push artefacts up to a repository
* Update the Javadoc
 * `git checkout gaffer2-[version]`
 * `mvn clean install javadoc:javadoc scm-publish:publish-scm`
