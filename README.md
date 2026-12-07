# NENA-ADM-012 Repository Templates

This repository contains template files for use with NENA artifact repositories.

---
## Table of Contents

* [Normative Status](#normative-status)
* [Folders and Files](#folders-and-files)
* [Usage](#usage)
* [Owner](#owner)
* [Change Log](#change-log)
* [Issues](#issues)
* [Contributing](#contributing)
* [Associated Documents](#associated-documents)
* [Other References](#other-references)
* [License](#license)
* [NENA Ethics & Code of Conduct Policy](#nena-ethics--code-of-conduct-policy)
* [NENA Intellectual Property Rights & Antitrust Policy](#nena-intellectual-property-rights--antitrust-policy)

---

## Normative Status

The content of this repository is non-normative. The templates it contains are non-normative templates as described in NENA-ADM-012.2 Section 5. NENA-ADM-012.2 is authoritative.

---

## Folders and Files

* [.github/](.github)
  * [pull_request_template.md](.github/pull_request_template.md) - Pull request template for this repository.
* [templates/](templates) - Files to copy into the root of a new NENA repository.
  * [.github/](templates/.github)
    * [ISSUE_TEMPLATE/](templates/.github/ISSUE_TEMPLATE) - Template GitHub issue templates, one per issue type.
      * [contribution.md](templates/.github/ISSUE_TEMPLATE/contribution.md)
      * [editorial.md](templates/.github/ISSUE_TEMPLATE/editorial.md)
      * [feature-request.md](templates/.github/ISSUE_TEMPLATE/feature-request.md)
      * [fix.md](templates/.github/ISSUE_TEMPLATE/fix.md)
      * [technical-support.md](templates/.github/ISSUE_TEMPLATE/technical-support.md)
    * [pull_request_template.md](templates/.github/pull_request_template.md) - Template pull request template.
  * [.gitignore](templates/.gitignore) - Template .gitignore.
  * [CHANGELOG.md](templates/CHANGELOG.md) - Template CHANGELOG.
  * [LICENSE.txt](templates/LICENSE.txt) - Template license.
  * [NOTICE.txt](templates/NOTICE.txt) - Template license notice.
  * [README.md](templates/README.md) - Template README.
* [.gitignore](.gitignore) - Files excluded from version control for this repository.
* [CHANGELOG.md](CHANGELOG.md) - Changelog for this repository.
* [LICENSE.txt](LICENSE.txt) - License for this repository.
* [NOTICE.txt](NOTICE.txt) - Notice for this repository.
* [README.md](README.md) - This document.

---

## Usage

To create or update a NENA repository, copy the entire contents of the
`templates` folder, including `.github/` and `.gitignore`, into the root of
the repository. Then customize each file in accordance with NENA-ADM-012.2-202Y:

Placeholders appear in three forms: highlighted text (`<mark>`) in README.md,
`[yyyy]` in NOTICE.txt, and `NENA-XXX-000.0-YYYY - v0.0.0` in CHANGELOG.md.
Replace all of them. Hidden comments (`<!-- -->`) quote the governing
NENA-ADM-012.2 rule for each section; leave them in place for future editors.

1. **README.md**: Replace every highlighted placeholder.
   * Normative Status: keep one of the two statements (Section 8).
   * Issues: keep Option A (GitHub Issues accepted) or Option B (not accepted)
     (Section 6.1). If Option B, delete the `.github/ISSUE_TEMPLATE` folder.
2. **CHANGELOG.md**: Record each release (Sections 7 and 10.4).
3. **NOTICE.txt**: Replace `[yyyy]` with the current year, and update it with
   any change to the Artifact (Section 10.3).
4. **LICENSE.txt**: Leave unchanged unless a different license has been
   approved by the DSC and NENA legal counsel (Section 9).
5. **.gitignore**: Uncomment the language sections that apply and add any
   repository-specific entries (Section 10).

The following cannot be carried in template files.

Repository Owner (the working group chair or co-chairs):

* **Repository Contacts**: Designate at least two Repository Contacts and notify NENA Committee
  Resource Management (CRM) of any changes (Section 2.1).
* **Notifications**: Set Watch to "All Activity" on the repository (Section 2).

Repository Contacts:

* **Notifications**: Set Watch to "All Activity" on the repository (Section 2.1).
* **Branch protection**: Prevent direct pushes to `main`; all changes are
  merged by Pull Request (Sections 1.4 and 1.5).
* **Topics** (Section 6.2): `nena`; each associated NENA document without a
  version number (e.g., `nena-sta-010`); `911` and `9-1-1` for repositories
  associated with 9-1-1; `ng911` and `ng9-1-1` for repositories associated
  with NG9-1-1; and any programming languages or data formats used.
* **Issue labels** (Option A only): Create the labels `Technical Support`,
  `Contribution`, `Feature Request`, `Fix`, and `Editorial` so the issue
  templates can apply them (Section 6.1).

Topics for this repository: `nena`, `nena-adm-012`.

---

## Owner

The owner of this repository approves all changes to the repository.

This repository is owned by the 
[Interface Specification Development Working Group](https://www.nena.org/page/Join_ISDWG).

**Contact:**

[Interface Specification Development Working Group Repository Contacts](mailto:adm12templates-contacts@nena.org)

---

## Change Log

Each release of this repository is recorded in [CHANGELOG.md](CHANGELOG.md), most recent first.
Prior releases are available from the repository's [release tags](https://github.com/NENA911/ADM12templates/tags).

---

## Issues

Found a bug or want to suggest an enhancement? Feel free to submit a new issue. Anyone may submit
an issue; NENA working group membership is not required.

Issues are labeled with one of the following types:

| Label | Use for |
|---|---|
| Technical Support | A general question about interpretation of the Artifact |
| Contribution | A contribution submitted during development of a NENA document |
| Feature Request | A feature not accounted for in the current version of an Artifact |
| Fix | A bug report in a published Artifact; typically generates a corrigendum |
| Editorial | A scrivener's error in a non-technical portion of an Artifact |

GitHub Issues are not a substitute for formal comments on a NENA document.
Issues within the scope of an active working group charter are addressed by
that working group. Issues outside that scope may result in a Future Work
item, a NENA Issue Submission Form (ISF), an erratum, or a corrigendum. The
Repository Owner reviews every issue and provides feedback.

---

## Contributing

Contact the [Repository Contacts](mailto:adm12templates-contacts@nena.org) with questions about this
repository. To report a problem or suggest a change, see [Issues](#issues).

Contributions follow NENA-ADM-012.2 Section 12.4.3:

1. Fork this repository to your own GitHub account (Contributor Repository).
2. Create a Feature Branch in your fork. The name is up to you;
   `feature/<description>` is common.
3. Commit your changes to the Feature Branch. Do not edit CHANGELOG.md.
4. Open a Pull Request from your Feature Branch to the Development Branch
   for the NENA document version (`dev/<STD-VER>`, e.g., `dev/NENA-STA-010.4`),
   not `main`. In the description, identify the entity requesting the change
   and include a proposed CHANGELOG entry. Enable squash commits.
5. Notify the NENA Working Group that owns the document version.

---

## Associated Documents

- NENA-ADM-012.2-202Y - NENA Rules for Use of Version Control Repositories

---

## Other References

None.

---

## License

This repository is licensed under the [Apache License 2.0](LICENSE.txt).
See [NOTICE.txt](NOTICE.txt) for the copyright and license notice.

---

## NENA Ethics & Code of Conduct Policy

By contributing to this repository, you agree to adhere to NENA's Ethics and Code of Conduct Policy available 
[here](https://www.nena.org/page/codeofconduct).

---

## NENA Intellectual Property Rights & Antitrust Policy


NENA requires an explicit Intellectual Property Rights & Antitrust Policy to 
conduct its daily work. The objectives of this policy are to:

1. Ensure that Members' and participating Entities’ IPR are protected;
2. Promote awareness of IPR issues among NENA Committees so as to permit 
   informed decision-making about the trade-offs associated with technical 
   alternatives encountered in committee work; and
3. Ensure that implementers producing products or services based on NENA 
   standards are not unreasonably inhibited by IPR licensing requirements.

See the full policy [here](https://www.nena.org/general/custom.asp?page=ipr).
