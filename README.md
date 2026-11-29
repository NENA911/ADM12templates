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
* [README.md](templates/README.md) - The template README.md for the repository.
* [NOTICE.md](templates/NOTICE.md)- The template license NOTICE.md for the repository.
* [LICENSE.md](templates/LICENSE.md) - The template license for the repository.
* [CHANGELOG.md](templates/CHANGELOG.md) - The template CHANGELOG for the repository.
* [.github/ISSUE_TEMPLATE](templates/.github/ISSUE_TEMPLATE) - Template GitHub issue templates, one per issue type.
* [.gitignore](templates/.gitignore) - The template .gitignore for the repository.
* [README.md](README.md) - This document.
* [NOTICE.md](NOTICE.md)- Notice for this repository.
* [LICENSE.md](LICENSE.md) - License  for the repository.
* [CHANGELOG.md](CHANGELOG.md) - Changelog for the repository.
* [.gitignore](.gitignore) - Files excluded from version control for this repository.

---

## Usage

When creating a new artifact repository, authors should include the four 
markdown files found in the `templates` directory in the root of the 
repository. Each template file MUST be customized in accordance with 
NENA-ADM-012.2-202Y.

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
