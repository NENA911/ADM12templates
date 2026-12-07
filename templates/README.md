# <mark>Title</mark>

<!-- NENA-ADM-012.2 Section 10.1: The <description> section SHOULD describe the purpose of the repository. -->
<mark>Description</mark>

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

<!-- NENA-ADM-012.2 Section 8: Repositories SHOULD be the authoritative and normative source for the content for any Artifact. If a repository is not normative, the repository README.md file and the associated NENA document(s) MUST explicitly declare the non-normative status of the repository. Keep ONE of the two statements below and delete the other. -->
<mark>The content of this repository is normative. This repository is the authoritative source for the Artifacts defined by the associated NENA document(s).</mark>

<mark>The content of this repository is non-normative. The associated NENA document(s) are authoritative.</mark>

---

## Folders and Files

* [.github/](.github)
  * [ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE) - GitHub issue templates, one per NENA-ADM-012.2 Section 6.1 issue type. Delete this folder if the repository does not accept GitHub Issues.
    * [contribution.md](.github/ISSUE_TEMPLATE/contribution.md)
    * [editorial.md](.github/ISSUE_TEMPLATE/editorial.md)
    * [feature-request.md](.github/ISSUE_TEMPLATE/feature-request.md)
    * [fix.md](.github/ISSUE_TEMPLATE/fix.md)
    * [technical-support.md](.github/ISSUE_TEMPLATE/technical-support.md)
  * [pull_request_template.md](.github/pull_request_template.md) - Pull request template prompting for NENA-ADM-012.2 Sections 1.5 and 12.4.3 information.
* [.gitignore](.gitignore) - Files excluded from version control. Uncomment the language sections that apply.
* [CHANGELOG.md](CHANGELOG.md) - Changelog for the repository.
* [LICENSE.txt](LICENSE.txt) - License for the repository.
* [NOTICE.txt](NOTICE.txt) - Notice for this repository.
* [README.md](README.md) - This document.

---

## Usage

<!-- NENA-ADM-012.2 Section 10.1: The <usage> section SHOULD include an explanation of how the repository is expected to be used. Example commands and workflow are RECOMMENDED. -->

<mark>Usage instructions</mark>

---

## Owner

<!-- NENA-ADM-012.2 Section 10.1: The <owner information> section MUST identify the owner of the repository and provide contact information for how to contact the owner. -->
<!-- NENA-ADM-012.2 Section 2: The Repository Owner is normally the working group that created the repo, or its successor. Section 2.1: NENA SHALL maintain a distribution list for Repository Contacts. Replace the highlighted Working Group name and URL, and the distribution list address. -->

The owner of this repository approves all changes to the repository.

This repository is owned by the 
<mark>[Working Group name](https://www.nena.org/page/WorkingGroupPage)</mark>.

**Contact:**

<mark>[Repository Contacts](mailto:repository-contacts@nena.org)</mark>

---

## Change Log

<!-- NENA-ADM-012.2 Section 7: Each release SHALL be recorded in a CHANGELOG.md file in the repository. Prior version history is available by browsing release tags. -->
Each release of this repository is recorded in [CHANGELOG.md](CHANGELOG.md), most recent first.
Prior releases are available from the repository's <mark>[release tags](https://github.com/NENA911/REPOSITORY-NAME/tags)</mark>.

---

## Issues

<!-- NENA-ADM-012.2 Section 6.1: Anybody may create an issue. Issues SHOULD be assigned a label corresponding to one of the allowed Issue types. GitHub Issues SHALL NOT be used as a substitute for formal comments. The Repository Owner SHALL shepherd all GitHub Issues received through the appropriate process and SHALL provide or facilitate feedback for all GitHub Issues received. Keep ONE of the two options below and delete the other: Option A if this repository accepts GitHub Issues (update the Issues link), Option B if it does not. -->

<mark>**Option A: GitHub Issues accepted**</mark>

Found a bug or want to suggest an enhancement? Check out previously logged
<mark>[Issues](https://github.com/NENA911/REPOSITORY-NAME/issues)</mark>. If you don't see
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

<mark>**Option B: GitHub Issues not accepted**</mark>

This repository does not accept GitHub Issues. To report a problem or
suggest a change, contact the <mark>[Repository Contacts](mailto:repository-contacts@nena.org)</mark>
or submit a NENA Issue Submission Form (ISF) to [crm@nena.org](mailto:crm@nena.org).

---

## Contributing

<!-- NENA-ADM-012.2 Section 10.1: The <contribution instructions> SHOULD document how to contact the NENA Repository Contacts. It SHOULD also include an explanation of how to report issues (e.g., whether GitHub Issues are accepted, or how to contact NENA for an ISF submission, etc.). Workflow per Section 12.4.3; Pull Request description requirement per Section 1.5. -->

Contact the <mark>[Repository Contacts](mailto:repository-contacts@nena.org)</mark> with questions about this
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

<!-- NENA-ADM-012.2 Section 10.1: The <associated documents> section MUST identify the NENA document ID and full title of the NENA document or documents that are associated with the content of the repository. -->

- <mark>Associated Document</mark>
- <mark>Associated Document</mark>
- <mark>Associated Document</mark>

---

## Other References

<!-- NENA-ADM-012.2 Section 10.1: The <other references> section SHOULD include references to non-NENA documents that users of the repository may find useful. This section MAY be omitted if there are no non-NENA references relevant to the repository. -->

- <mark>Other Reference</mark>
- <mark>Other Reference</mark>
- <mark>Other Reference</mark>

---

## License

<!-- NENA-ADM-012.2 Section 10.1: The License information section SHOULD be included as presented in the template. -->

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
