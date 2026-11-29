# NENA-ADM-012 Repository Templates

This repository contains template markdown files for use with NENA artifact repositories.

---
## Table of Contents

* [Normative Status](#normative-status)
* [Folders and Files](#folders-and-files)
* [Usage](#usage)
* [Owner](#owner)
* [Change Log](#change-log)
* [Issues](#issues)
* [Contributing](#contributing)
* [Known Issues](#known-issues)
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
  * [LICENSE.md](templates/LICENSE.md) - Template license.
  * [NOTICE.md](templates/NOTICE.md) - Template license notice.
  * [README.md](templates/README.md) - Template README.
* [.gitignore](.gitignore) - Files excluded from version control for this repository.
* [CHANGELOG.md](CHANGELOG.md) - Changelog for this repository.
* [LICENSE.md](LICENSE.md) - License for this repository.
* [NOTICE.md](NOTICE.md) - Notice for this repository.
* [README.md](README.md) - This document.

---

## Usage

To create or update a NENA repository, copy the entire contents of the
`templates` folder, including `.github/` and `.gitignore`, into the root of
the repository. Then customize each file in accordance with NENA-ADM-012.2-202Y:

Placeholders appear in three forms: highlighted text (`<mark>`) in README.md,
`[yyyy]` in NOTICE.md, and `NENA-XXX-000.0-YYYY - v0.0.0` in CHANGELOG.md.
Replace all of them. Hidden comments (`<!-- -->`) quote the governing
NENA-ADM-012.2 rule for each section; leave them in place for future editors.

1. **README.md**: Replace every highlighted placeholder.
   * Normative Status: keep one of the two statements (Section 8).
   * Issues: keep Option A (GitHub Issues accepted) or Option B (not accepted)
     (Section 6.1). If Option B, delete the `.github/ISSUE_TEMPLATE` folder.
2. **CHANGELOG.md**: Record each release (Sections 7 and 10.4).
3. **NOTICE.md**: Replace `[yyyy]` with the current year, and update it with
   any change to the Artifact (Section 10.3).
4. **LICENSE.md**: Leave unchanged unless a different license has been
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

### Review and Release Tags

During each review cycle (Section 3.2), the Development Branch Maintainer tags
the candidate commit on the Development Branch, never on `main`:

* `<NENA-DOC>-<review>-<#>` at the start of the review, e.g.,
  `NENA-STA-010.3.1-working-group-review-1`
* `<NENA-DOC>-<review>-<#>-complete` after comment resolution

`<review>` is `working-group-review`, `all-committee-review`, or `public-review`.
`<NENA-DOC>` is the document number without the year.

On publication (Sections 3.1, 7, and 12.4.5):

1. The Development Branch Maintainer adds the CHANGELOG.md entry on the
   Development Branch.
2. The Development Branch is merged into `main` by Pull Request.
3. The Repository Contacts tag the release commit on `main` with the Artifact
   version tag (e.g., `v2.3.1`), noting the document version in the tag
   description.
4. The Repository Contacts tag the same commit with the document version tag
   (e.g., `NENA-STA-010.3f-2021`).
5. The Repository Contacts publish a GitHub Release using the document
   version tag, not the Artifact version tag.

Only release tags are permitted on `main` (Section 3.3).

### Cross-Repository References

References to an Artifact in another NENA repository use a GitHub permalink
to a release tag (document version or Artifact version tag), never a branch
or an untagged commit. This includes Git submodules and Git LFS references.
Before publication, a Development Branch may reference a Development Branch
or review tag; these references are updated to release tags at publication
(Section 11).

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

Found a bug or want to suggest an enhancement? Check out previously logged
[Issues](https://github.com/NENA911/ADM12templates/issues). If you don't see
what you're looking for, feel free to submit a new issue. Anyone may submit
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

## Known Issues

Open items in the NENA-ADM-012.2 draft for resolution by the Interface
Specification Development Working Group:

1. **Optional use of GitHub Issues (Section 6.1).** Section 6.1 permits
   working groups to use GitHub Issues for discussion beyond the Artifacts
   (MAY), and Section 10.1 refers to "whether GitHub Issues are accepted,"
   but Sections 2 and 6.1 impose unconditional Repository Owner duties for
   all Issues received. Proposed clarification: "Repository Owners MAY
   disable GitHub Issues; if Issues are enabled, the following requirements
   apply." The README template's Issues section offers both options pending
   resolution.

2. **Errata branch naming (Section 12.4.5).** Errata/Corrigenda Process
   Initialization step 4 requires the branch to be named `errata/<STD-VER>`,
   but its example is `corrigendum/NENA-STA-010.3f`. The working group should
   either correct the example to `errata/NENA-STA-010.3f` or, since footnote 3
   distinguishes errata from corrigenda, specify both prefixes (`errata/` for
   errata, `corrigendum/` for corrigenda).

3. **Stale cross-references and structure.** The following internal
   references do not match the draft's current section numbering:

   | Location | Current text | Should reference |
   |---|---|---|
   | Section 1 | see Section "Readme" | Section 10.1 README.md Contents |
   | Section 1.2 (Git Terms) | specified in section 14.1 | Git Terms table in Section 15 |
   | Section 10 | Example templates are provided in Section 13 | Section 14 Dependencies (Table 14-1) |
   | Section 10.1 | as presented in the template above | No template appears in the document; reference Table 14-1 |
   | Section 10.2 | per Section 8 Licensing Terms | Section 9 Licensing Terms |
   | Section 10.2, 10.3 | template introduced in Section 13 Dependencies | Section 14 Dependencies |
   | Section 10.4 | Artifact described in Section 13 | Section 14 Dependencies |
   | Section 12.1 | Section 16 Abbreviations, Terms, and Definitions | Section 15 |
   | Section 12.4.5 Document Reviews, steps 5 and 8 | Section 5.2 Review Tags | Section 3.2 Review Tags |
   | Section 12.4.5 Errata Publication, step 7 | Section 13.4.5.3 Publication | Section 12.4.5 Publication |
   | Section 12.4.6 | stable URL provided by NENA at Section 13 Dependencies | Section 14; Table 14-1 does not list the examples URL (Reference [13]) |

   Also: the Table of Contents lists "Tags" twice (Sections 3 and 4), and
   Section 12.4.5 Document Reviews begins with an empty step 1.

4. **Review tag applied to the Main Branch.** The tag
   `NENA-ADM-012.2-working-group-review-1` was applied to the Main Branch
   (commit `3b80954`), before the repository restructure on
   `dev/NENA-ADM-012.2`. Section 3.2 requires review tags on the Development
   Branch, and Section 3.3 prohibits tags other than release tags on the Main
   Branch. Table 14-1 links to this tag, so readers reach outdated content.
   Proposed resolution: the Repository Contacts apply the next review tag to
   the Development Branch, update Table 14-1 to reference it, and remove the
   misplaced tag from the Main Branch.

5. **Repository notifications and Owner contact (Sections 2 and 2.1).**
   Section 2 requires the Repository Owner to watch "all activity," and
   Section 2.1 separately requires each Repository Contact to do so. In
   practice the Owner is the working group's chair or co-chairs, who may not
   use GitHub. The apparent intent is that at least two people representing
   the Owner always receive repository activity. Separately, Section 2.1
   requires a NENA-maintained distribution list for Repository Contacts but
   not for the Owner, so Owner contact information defaults to individual
   chair email addresses that go stale when chairs change. Proposed
   clarification: "At least two individuals, drawn from the Repository Owner
   or its designated Repository Contacts, SHALL receive notifications for all
   activity on the repository. The Repository Owner's contact information
   SHALL be a NENA-maintained working group distribution list."

6. **Squash merges and review tag traceability (Sections 3.2 and 12.4.5).**
   Publication squash-merges the Development Branch into the Main Branch and
   then deletes the Development Branch. Review-tagged commits remain
   reachable through their tags but are not part of the Main Branch history,
   so there is no Git-level link between the final review-complete commit
   and the release commit. Publication steps that follow the last review
   (CHANGELOG.md entry, version identifiers) also mean the release commit
   can differ from the reviewed commit. The working group should decide
   whether this requires clarification.

---

## Associated Documents

- NENA-ADM-012.2-202Y - NENA Rules for Use of Version Control Repositories

---

## Other References

None.

---

## License

This repository is licensed under the [Apache License 2.0](LICENSE.md).
See [NOTICE.md](NOTICE.md) for the copyright and license notice.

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
