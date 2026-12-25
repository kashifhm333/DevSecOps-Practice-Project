# Dependabot Practice Lab

A hands-on DevSecOps lab demonstrating how GitHub Dependabot identifies
outdated npm dependencies, proposes updates through Pull Requests, and
how to verify an update locally.

> **Lab repository:** `kashifhm333/Dependabot-Practice-Lab`\
> **Technology:** Node.js, npm, Git, GitHub, Dependabot\
> **Example dependency:** Lodash\
> **Original version:** `4.17.20`\
> **Dependabot branch version observed:** `4.18.1`

------------------------------------------------------------------------

## 1. Lab objectives

In this lab, you practice how to:

1.  Create a small Node.js project.
2.  Add an intentionally old Lodash dependency for testing.
3.  Configure Dependabot to check npm dependencies.
4.  Push the project and configuration to GitHub.
5.  Observe Dependabot create a dependency-update Pull Request.
6.  Fetch and inspect Dependabot's branch locally.
7.  Install and verify the proposed dependency version.
8.  Understand the difference between version updates and security
    updates.

This is a practice repository. Do not use real credentials or
intentionally vulnerable dependencies in production projects.

## 2. What is Dependabot?

Dependabot is a GitHub service that helps keep project dependencies up
to date. It can:

-   Check configured package ecosystems for newer dependency versions.
-   Open Pull Requests proposing version updates.
-   Report known vulnerabilities through Dependabot alerts when GitHub
    can identify affected dependencies.
-   Create security update Pull Requests when security updates are
    enabled and a suitable update is available.

Dependabot does not automatically prove that a new version is compatible
with your application. Review and test its proposed changes before
merging.

## 3. Project structure

The practice project uses this structure:

``` text
Dependabot-Practice-Lab/
├── .github/
│   └── dependabot.yml
├── node_modules/
├── package.json
├── package-lock.json
└── README.md
```

### What each item does

  -----------------------------------------------------------------------
  File or directory                   Purpose
  ----------------------------------- -----------------------------------
  `.github/`                          Stores GitHub-specific repository
                                      configuration.

  `.github/dependabot.yml`            Tells Dependabot which package
                                      ecosystems and directories to
                                      check, and how often.

  `node_modules/`                     Contains locally installed npm
                                      packages. It is normally not
                                      committed to Git.

  `package.json`                      Describes the Node.js project and
                                      declares its dependencies and
                                      scripts.

  `package-lock.json`                 Records the resolved dependency
                                      tree and versions for reproducible
                                      installations.

  `README.md`                         Explains the project and the
                                      practical lab.
  -----------------------------------------------------------------------

**Important:** Dependabot configuration belongs at
`.github/dependabot.yml`. It is not a GitHub Actions workflow, so it
does not belong inside `.github/workflows/`.

## 4. Create the Node.js project

### Step 1 --- Initialize npm

``` bash
npm init -y
```

This creates a `package.json` file with default project metadata.

### Step 2 --- Install the practice dependency

``` bash
npm install lodash@4.17.20 --save-exact
```

This installs Lodash version `4.17.20` and saves that exact version in
`package.json`.

Lodash is a JavaScript utility library. In this lab, an older version is
used so Dependabot can demonstrate an update.

### Step 3 --- Inspect the installed version

``` bash
npm list lodash
```

This prints the installed Lodash dependency and its version.

The initial local result recorded during the exercise was:

``` text
└── lodash@4.17.20
```

### Step 4 --- Inspect project files

``` bash
ls
```

This lists the files and directories in the current directory. The
recorded output included `node_modules`, `package.json`,
`package-lock.json`, and `README.md`.

## 5. Configure Dependabot

Create the GitHub configuration directory and file:

``` bash
mkdir -p .github
nano .github/dependabot.yml
```

Add the following configuration:

``` yaml
version: 2

updates:
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: daily
```

### Explain every setting

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  `version: 2`                        Uses Dependabot configuration
                                      format version 2.

  `updates:`                          Starts the list of update
                                      configurations.

  `package-ecosystem: npm`            Tells Dependabot to check npm
                                      dependencies.

  `directory: "/"`                    Looks for npm dependency files in
                                      the repository root.

  `schedule:`                         Defines when Dependabot checks for
                                      updates.

  `interval: daily`                   Requests a daily update check.
  -----------------------------------------------------------------------

If your `package.json` is in a subdirectory, change `directory` to that
path. For example, use `"/app"` if the npm project is in the
repository's `app/` directory.

### Version updates versus security updates

These features are related but different:

  -----------------------------------------------------------------------
  Feature                             What it does
  ----------------------------------- -----------------------------------
  Dependabot version updates          Checks for newer releases according
                                      to the configured schedule and
                                      update rules.

  Dependabot alerts                   Notifies you when GitHub identifies
                                      a dependency affected by a known
                                      advisory.

  Dependabot security updates         Can open Pull Requests to update
                                      vulnerable dependencies when an
                                      applicable fix is available and the
                                      feature is enabled.
  -----------------------------------------------------------------------

The `dependabot.yml` schedule configures version-update checks. Security
alerts and security updates also depend on the repository's security
settings and available advisory/fix information.

## 6. How Dependabot knows about updates and vulnerabilities

Dependabot and GitHub use several sources of information:

### A. Dependency files and the dependency graph

GitHub examines supported dependency manifests and lockfiles, such as:

-   `package.json`
-   `package-lock.json`

These files help GitHub identify the dependencies and versions used by
the project. Lockfiles can also help identify transitive
dependencies---packages brought in by another dependency.

### B. Package registries

For npm projects, the npm registry provides package release information.
Dependabot can compare the version used by the project with versions
available from the registry.

Other ecosystems use their corresponding registries, such as PyPI for
Python packages and the Terraform Registry for Terraform providers and
modules.

### C. GitHub Advisory Database

GitHub's advisory database contains information about known security
vulnerabilities. Advisory records can include affected version ranges,
patched versions, severity, and identifiers such as CVEs or GHSAs.

GitHub compares known advisories with dependency information to identify
potentially vulnerable dependencies.

### D. Dependabot proposes an update

When an update is appropriate, Dependabot can create a branch, update
dependency files, and open a Pull Request. The developer remains
responsible for reviewing, testing, and merging the change.

**Remember:**

-   A package registry provides available package versions.
-   Dependency files and the dependency graph show what the project
    uses.
-   Security advisories describe known vulnerabilities and affected
    versions.
-   Dependabot uses this information to propose updates.

## 7. Commit and push the project

Stage the configuration and npm dependency files:

``` bash
git add .github/dependabot.yml package.json package-lock.json
```

Create a commit:

``` bash
git commit -m "Add outdated dependency for Dependabot testing"
```

Push the commit to the main branch:

``` bash
git push origin main
```

### What these Git commands mean

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `git add`                           Stages selected files for the next
                                      commit.

  `git commit -m "..."`               Creates a commit containing staged
                                      changes.

  `git push origin main`              Sends local commits on `main` to
                                      the remote named `origin`.
  -----------------------------------------------------------------------

After the configuration and dependency files are pushed, GitHub can
process the Dependabot configuration.

## 8. Enable and observe Dependabot on GitHub

In the repository settings, find the security configuration area.
Depending on GitHub's interface, it may be called **Code security and
analysis** or **Advanced Security**.

Check the availability and status of:

-   Dependabot alerts
-   Dependabot security updates

The exact options available can depend on repository visibility,
organization policy, and GitHub plan.

To inspect version-update activity, open the repository's Insights and
dependency graph / Dependabot area. GitHub may show the update
configuration, check status, logs, and a manual **Check for updates**
option.

Dependabot's daily schedule does not mean you must run a GitHub Actions
workflow manually. Dependabot version updates are managed by GitHub.

## 9. What happened in this practice run?

The recorded GitHub result showed Dependabot opened Pull Request **#1**
to update Lodash.

  Detail             Observed result
  ------------------ ----------------------------------------------
  Dependency         `lodash`
  Previous version   `4.17.20`
  Proposed version   `4.18.1`
  Pull Request       `#1`
  Source branch      `dependabot/npm_and_yarn/lodash-4.18.1`
  Target branch      `main`
  Merge conflicts    None reported in the recorded PR information

Dependabot's automated work included creating a branch, changing
dependency files, and opening a Pull Request.

The proposed version shown in this exercise was `4.18.1`. Do not assume
every future Dependabot run will propose the same version; available
versions and update rules can change.

## 10. Local Git and npm commands used during verification

The following commands were run during the practical exercise.

### A. Switch to main

``` bash
git checkout main
```

Switches the working directory to the local `main` branch.

Recorded output confirmed that the local branch was already on `main`
and up to date with `origin/main`.

### B. Pull the latest main branch

``` bash
git pull origin main
```

Fetches and integrates changes from `origin/main` into the current local
branch.

At that point, the recorded output said the branch was already up to
date.

### C. Install dependencies

``` bash
npm install
```

Installs dependencies declared by the project and updates the local
installation as needed. npm also reported audit information.

The recorded output included:

``` text
1 high severity vulnerability
```

### D. Check the Lodash version

``` bash
npm list lodash
```

The recorded output on `main` was:

``` text
└── lodash@4.17.20
```

This showed that the local `main` branch still had the old version at
that stage.

### E. Fetch remote branch information

``` bash
git fetch origin
```

Downloads remote branch and commit information without merging it into
the current branch.

The recorded output showed that Git discovered the remote Dependabot
branch:

``` text
origin/dependabot/npm_and_yarn/lodash-4.18.1
```

### F. Check out the Dependabot branch

``` bash
git checkout dependabot/npm_and_yarn/lodash-4.18.1
```

Switches to the Dependabot update branch. Git created a local tracking
branch for the remote branch.

### G. Perform a clean dependency installation

``` bash
npm ci
```

Removes the existing `node_modules` directory and installs dependencies
from the lockfile. It is useful for checking the exact dependency tree
proposed by the branch.

The recorded output included:

``` text
found 0 vulnerabilities
```

### H. Verify the proposed version

``` bash
npm list lodash
```

The recorded output on the Dependabot branch was:

``` text
└── lodash@4.18.1
```

This verified that the branch contained the proposed Lodash version.

### What the verification demonstrated

  ------------------------------------------------------------------------
  Where the command was               Lodash version npm audit result
  run                                                recorded
  --------------------- ---------------------------- ---------------------
  Local `main` branch                      `4.17.20` 1 high severity
                                                     vulnerability

  Dependabot update                         `4.18.1` 0 vulnerabilities
  branch                                             
  ------------------------------------------------------------------------

These are the results reported by npm in this particular exercise. An
audit result applies to the dependency tree npm audited at that time; it
is not a guarantee that the entire application or system is
vulnerability-free.

## 11. Important Git concepts from this lab

### `git fetch` versus `git pull`

  -----------------------------------------------------------------------
  Command                             What it does
  ----------------------------------- -----------------------------------
  `git fetch origin`                  Downloads remote information but
                                      does not merge it into your current
                                      branch.

  `git pull origin main`              Fetches and integrates the remote
                                      `main` branch into your current
                                      branch.
  -----------------------------------------------------------------------

### `git checkout`

``` bash
git checkout main
```

Switches to the `main` branch.

``` bash
git checkout dependabot/npm_and_yarn/lodash-4.18.1
```

Switches to the Dependabot update branch.

A branch lets you work with a separate set of commits without
immediately changing `main`.

### `npm install` versus `npm ci`

  -----------------------------------------------------------------------
  Command                             Main purpose
  ----------------------------------- -----------------------------------
  `npm install`                       Installs dependencies and can
                                      update the lockfile when needed.

  `npm ci`                            Performs a clean installation based
                                      on the lockfile and requires it to
                                      agree with `package.json`.
  -----------------------------------------------------------------------

### `npm list`

Displays installed packages and their dependency versions.

``` bash
npm list lodash
```

This is a quick way to verify which Lodash version is installed locally.

## 12. Correct Pull Request workflow

For a normal Dependabot update, you do not need to manually check out
its branch if you are going to review and merge through GitHub.

The simple workflow is:

``` text
Dependabot detects an update
          |
          v
Creates an update branch
          |
          v
Opens a Pull Request
          |
          v
You review the changes
          |
          v
You test the proposed update
          |
          v
Merge the Pull Request on GitHub
          |
          v
Update your local main branch
          |
          v
Verify the dependency version
```

After merging the Pull Request on GitHub, run these commands locally:

``` bash
git checkout main
git pull origin main
npm install
npm list lodash
```

Expected dependency output:

``` text
└── lodash@4.18.1
```

The recorded practice session verified the update on the Dependabot
branch. The supplied terminal history does not establish whether Pull
Request #1 was subsequently merged. Complete the merge and run the
commands above to finish the lab.

## 13. What you learned

  Tool / technology          Concepts practiced
  -------------------------- --------------------------------------------------------
  Git                        `add`, `commit`, `push`, `fetch`, `pull`, `checkout`
  GitHub                     Repository, branches, Pull Requests
  Dependabot                 Version updates, update branches, update Pull Requests
  npm                        `init`, `install`, `ci`, `list`
  `package.json`             Declaring project dependencies
  `package-lock.json`        Recording resolved dependency versions
  Dependency graph           Identifying direct and transitive dependencies
  GitHub Advisory Database   Known vulnerability information
  DevSecOps                  Managing dependency risk during development

## 14. Next learning steps

After completing this lab, continue with:

1.  **Trivy:** Scan a Docker image for vulnerable operating-system
    packages and application dependencies.
2.  **Gitleaks:** Add secret scanning to your CI pipeline.
3.  **Dependabot:** Keep npm dependencies updated through automated Pull
    Requests.
4.  **GitHub Actions:** Run tests and security scans when code is pushed
    or a Pull Request is opened.
5.  **Checkov:** Scan Terraform configuration for insecure
    infrastructure settings.

A possible future pipeline is:

``` text
Developer pushes code / opens Pull Request
                    |
                    v
              GitHub Actions
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Gitleaks   Tests     Trivy
          |         |         |
          +---------+---------+
                    |
                    v
             Review results
                    |
                    v
              Merge changes
```

Dependabot operates alongside this pipeline by proposing dependency
updates. GitHub Actions can then test and scan those Pull Requests.

------------------------------------------------------------------------

## Final takeaway

This lab demonstrates a practical dependency-update workflow:

-   You introduced an old dependency.
-   You configured Dependabot.
-   GitHub generated a real dependency-update Pull Request.
-   You fetched and checked out the proposed update branch.
-   You used `npm ci` and `npm list` to verify the updated dependency.
-   You observed npm report zero vulnerabilities for the updated
    dependency tree.

**The key DevSecOps principle:** Automate dependency discovery and
update proposals, but always review and test changes before merging them
into your main branch.