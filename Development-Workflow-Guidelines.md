# Contributing Guidelines

The Gitflow Workflow is a branching model that supports software development focused on scheduled releases and continuous delivery. It utilizes multiple long-lived branches to manage development and release cycles. Below is an overview of the main branches and their roles in the workflow:

- **Main Branch:** Stores the official release history of the project.
- **Develop Branch:** Acts as an integration branch for feature development, where individual feature branches are merged.
- **Feature Branches:** Long-lived branches for developing new features, branched off from the develop branch.
- **Release Branches:** Created to prepare for a release, allowing stabilization, bug fixes, and release-oriented tasks.

## Feature Branches

- Features reside in their own branches, originating from the develop branch.
- To create a feature branch:

  - **Without Git-flow Extensions:**
    ```bash
    git checkout develop
    git checkout -b feature-branch-name
    ```
  - **Using Git-flow Extensions:**
    ```bash
    git flow feature start feature-branch-name
    ```
- After completing the feature, merge it back into the develop branch.

## Release Branches (reserved for Technical Lead)

- Initiated to prepare for a release, allowing only bug fixes, documentation, and release-related tasks.

- **TECHNICAL LEAD'S RESPONSIBILITY**: Create a release branch, detailing the bug fixes or new features included, in the Discord text channel named "`release-notes`."

- To create a release branch:

  - **Without Git-flow Extensions:**
    ```bash
    git checkout develop
    git checkout -b release-1.0.0
    ```
  - **Using Git-flow Extensions:**
    ```bash
    git flow release start 1.0.0
    ```
- Once ready, merge the release branch into both main and develop.

### Versioning Guidelines

- **Semantic Versioning (SemVer):**
  - Follow the SemVer format: `MAJOR.MINOR.PATCH`
  - Increment the:
    - **MAJOR** version for incompatible API changes,
    - **MINOR** version for backward-compatible feature additions, and
    - **PATCH** version for backward-compatible bug fixes.
  - Example: `1.0.0`, `2.1.3`, `3.0.0-beta.1`

- **Release Notes and Tags:**
  - Provide release notes or changelogs to document changes in each version.
  - Create tags or releases on main for each version using the agreed-upon version number.


## Contributing Workflow

1. Clone the repository: `git clone https://github.com/priyank1968/CloverEmployeeAppointment`
2. Create a new branch for your feature: `git checkout -b feature-name develop`
3. Work on your feature and make commits.
4. Push your feature branch to the repository: `git push origin feature-name`
5. Create a pull request targeting the `develop` branch.
6. Discuss and review the pull request with team members.
7. Merge the feature branch into `develop` after approval.

## Additional References

Refer to the Discord text channel named "`contribution-templates`" for template messages for commits, pull requests, and release notes.

For further details and examples, refer to [Vincent Driessen's original article on Gitflow](https://nvie.com/posts/a-successful-git-branching-model/).
