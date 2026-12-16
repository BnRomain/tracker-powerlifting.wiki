## 🚀 Why automate a documentation repository?

PowerLift Tracker was my first project on GitHub: a place to share the Google Sheets template and its user guides, and to learn the basics of the platform.

The spreadsheet lives in Google Drive, so this repository contains no code, only documentation. It still deserves the care of a software project: a broken link to a screenshot, a table of contents that points to a renamed heading or a workflow with too many permissions are real defects, and they can be detected automatically.

In September 2026, I applied to this repository the CI/CD, automation and security setup I had first built on my [jpeg-compression](https://github.com/BnRomain/jpeg-compression) project, adapted to a documentation-only repository.

---

## 🔄 Continuous integration with GitHub Actions

On every `push` to `main` and on every **pull request**, several workflows run:

| Workflow | File | Purpose |
| --- | --- | --- |
| Documentation | `docs.yml` | lints every Markdown file with markdownlint, then checks the links, heading anchors and images with lychee |
| Dependency review | `dependency-review.yml` | blocks a pull request that adds a vulnerable dependency |
| CodeQL | GitHub default setup | security analysis of the GitHub Actions workflows |

```text
        Push / Pull Request
                 ↓
           GitHub Actions
      ↙          ↓          ↘
markdownlint   lychee   Dependency review
      ↘          ↓          ↙
              CodeQL
                 ↓
              ✅ / ❌
```

### markdownlint

markdownlint checks the structure of the Markdown files: heading levels, blank lines around lists and code blocks, a language on every code block, no bare URL. The rules are configured in `.markdownlint-cli2.yaml`: long lines are allowed because prose is not wrapped, and the same heading can appear in different sections of the user guides.

### lychee

lychee checks that every link resolves. It runs in **offline** mode: it checks the links to files of the repository, the heading anchors (for example the tables of contents of the user guides) and the images, but not the external sites. Otherwise, an external site temporarily down would block every pull request, including the Dependabot ones.

This check matters here: the user guides display nine screenshots, and when they moved to `docs/images/`, a single forgotten path would have been caught before the merge.

Both tools can be run locally with the same configuration, as described in the [contributing guide](https://github.com/BnRomain/tracker-powerlifting/blob/main/CONTRIBUTING.md).

---

## 🤖 Dependabot

**Dependabot** monitors the dependencies of the repository. Without any package manifest, these are the GitHub Actions used by the workflows: `actions/checkout`, `markdownlint-cli2-action`, `lychee-action` and `dependency-review-action`.

Dependabot checks for new versions every week and opens pull requests automatically. Dependabot security updates are enabled as well.

### Grouping updates

**Patch** and **minor** updates are grouped into a single pull request, so that several small updates do not create many separate pull requests.

**Major** updates are kept separate, so that one that breaks the checks stays open on its own without holding back the others.

---

## ⚡ Auto-merge

A workflow automatically enables auto-merge for every Dependabot pull request:

```text
Dependabot detects an update
              ↓
        Pull Request
              ↓
   dependabot-automerge workflow
              ↓
      Auto-merge enabled
   (patch, minor and major)
              ↓
       Required checks
        ↙           ↘
     Pass           Fail
       ↓              ↓
 Automatic merge   Stays open
```

Auto-merge does not merge immediately: GitHub waits until the **required checks** of the `main` branch have passed (see below). Major updates first stayed manual, with a comment asking for a review; they now merge the same way, and the files Dependabot updates have no code owner in `CODEOWNERS`, so its pull requests no longer request a review.

This workflow is the only one with write permissions. It only runs for pull requests opened by Dependabot in this repository, and runs no third-party action: only the `gh` command line preinstalled on the runner.

The workflow writes its commands as block scalars (`run: |`): a lesson learned on jpeg-compression, where a colon followed by a space inside a one-line command made the YAML file invalid.

---

## 🛡️ Protection of the `main` branch

A **ruleset** protects the main branch:

* every change goes through a pull request;
* required checks: `docs` and `dependency-review`;
* the branch no longer has to be up to date with `main` before merging: Dependabot only rebases its pull requests on a conflict, so one that was merely behind `main` stayed blocked;
* the branch cannot be deleted and its history cannot be rewritten.

---

## 🔐 Security

### Code scanning

**CodeQL** (default setup) analyzes the GitHub Actions workflows on every pull request, on every push to `main` and every week. For workflows, it looks for problems such as untrusted input (a pull request title, a branch name) used in a script, or tokens with more permissions than needed.

### Least privilege

The default token of the workflows is read-only, and each workflow declares its own `permissions`. Only the auto-merge workflow can write, as described above.

### Other measures

* **Secret scanning** with push protection blocks any committed credential.
* **Private vulnerability reporting** lets anyone report a vulnerability without making it public, as described in `SECURITY.md`.
* **Dependency review** blocks pull requests that add a dependency with a known vulnerability of moderate severity or higher.

```text
Dependabot + Dependency review
    ↓
Dependency security

Code Scanning (CodeQL)
    ↓
Workflow security

markdownlint + lychee
    ↓
Documentation quality

Branch protection
    ↓
Control over integration
```

---

## 🤝 Community standards

The repository follows the community standards recommended by GitHub:

| File | Purpose |
| --- | --- |
| `README.md` | project presentation, badges and getting started |
| `LICENSE` | MIT License |
| `CONTRIBUTING.md` | how to propose a change to the template or the documentation |
| `CODE_OF_CONDUCT.md` | Contributor Covenant 2.1 |
| `SECURITY.md` | private vulnerability reporting and training data privacy |
| `.github/ISSUE_TEMPLATE/` | forms for bug reports and feature requests |
| `.github/pull_request_template.md` | checklist for every pull request |
| `.github/CODEOWNERS` | automatic review requests, except on the files Dependabot updates |
| `CITATION.cff` | citation metadata ("Cite this repository" button) |
| `CHANGELOG.md` | version history |
| `.editorconfig`, `.markdownlint-cli2.yaml` | shared editor and lint settings |

---

## 🏷️ Versioning and releases

The project follows **Semantic Versioning** (`MAJOR.MINOR.PATCH`), adapted to a spreadsheet template:

* **MAJOR**: incompatible change that requires starting from a new copy, for example a layout that moves the input cells;
* **MINOR**: new backward-compatible feature, such as a new chart, metric or exercise label;
* **PATCH**: backward-compatible fix of a formula or of the documentation.

Each version is published as a **GitHub release** with a `vX.Y.Z` tag, and `CHANGELOG.md` is updated at the same time. The release notes are generated from the merged pull requests and grouped by label, as configured in `.github/release.yml`.

* `v1.0.0`: the template and its user guides, January 2026.
* `v1.0.1`: documentation reorganized and corrected, community standards and automation, September 2026.

---

## 📌 Result

```text
Change the documentation
    ↓
Open a pull request
    ↓
markdownlint and lychee
    ↓
Dependency review and CodeQL
    ↓
Required checks
    ↓
Merge
```

And for dependencies:

```text
Dependabot
    ↓
Update detected
    ↓
Pull request
    ↓
Checks
    ↓
Checks pass → Auto-merge (patch, minor and major)
Checks fail → Stays open
```

A small documentation repository thus gets the same guarantees as a code project: every change is checked before it reaches `main`, and dependencies stay up to date without manual work.
