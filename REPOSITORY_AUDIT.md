# Repository Portfolio Audit

**Audit date:** 2026-12-10  
**Organization:** Alosimi Education & Technology  
**Parent ecosystem:** M.GH.AL Technology Ecosystem  
**Maintainer attribution:** Developed and maintained by Mohammed Ghaleb Alaosimi.

## Executive summary

The organization currently exposes five project repositories and one organization-metadata repository. The five project repositories are not equally distinct: three academic-system repositories contain substantial identical files and matching package manifests. Their product boundaries must be clarified before they are described as separate products or consolidated.

This audit records evidence found in repository metadata, root directory listings, README files, package manifests, architecture notes, and selected tests. It is a documentation and repository-structure review, not a complete source-code security audit or a runtime acceptance test.

## Repository inventory

| Repository | Evidence-based description | Observations |
|---|---|---|
| [almanar-college-portal](https://github.com/Alosimi-Education-Technology/almanar-college-portal) | Standalone Al-Manar College portal. Root workspace includes a Node.js/Express/Prisma backend and React/Vite frontend, plus mobile and documentation directories. | Its project context identifies it as a standalone college portal. The README's ISC license statement was unsupported by a repository LICENSE file and is clarified in [PR #4](https://github.com/Alosimi-Education-Technology/almanar-college-portal/pull/4). |
| [yemen-universities-student-system](https://github.com/Alosimi-Education-Technology/yemen-universities-student-system) | Academic/student-management codebase with Node.js/Express/Prisma and React/Vite components. | Its README explicitly distinguishes implemented scheduling/student-management foundations from broader multi-institution direction. Its root package and many documents match files in the Al-Manar and AcademicOS repositories. |
| [AcademicOS](https://github.com/Alosimi-Education-Technology/AcademicOS) | Repository whose README title is “Manar Schedule System”; its root package name is `almanar-college-system-root`. | The root package manifest and multiple project documents match Yemen Universities Student System. Its independent product name and scope remain unresolved. |
| [CampusOS](https://github.com/Alosimi-Education-Technology/CampusOS) | Flutter academic productivity application. The repository contains Core, Domain, Data, Presentation, and feature modules, plus a test directory. | The README and package identify the application as Academic OS / `academic_os`. The database uses SQLite via sqflite; the database file is not encrypted. SQLCipher is described as planned, not present in the declared dependencies. |
| [CipherSphere](https://github.com/Alosimi-Education-Technology/CipherSphere) | Python/PyQt6 desktop learning application for cryptographic algorithms and mathematical operations. | The repository includes separate cipher modules and PyInstaller/Inno Setup packaging files. The README has been revised to describe it as an educational tool, not an audited production cryptographic library. |
| [.github](https://github.com/Alosimi-Education-Technology/.github) | Organization identity, brand guidance, and public profile content. | The organization identity and profile changes are proposed in [PR #1](https://github.com/Alosimi-Education-Technology/.github/pull/1). |

## Verified repository overlap

The following exact Git blob SHA matches were observed across the three academic-system repositories:

- `ALMANAR_PROJECT_CONTEXT.md`: identical in Al-Manar College Portal, Yemen Universities Student System, and AcademicOS.
- `AL_MANAR_UI_ARCHITECTURE_REPORT.md`: identical in all three repositories.
- `backend/package.json`: identical in all three repositories.
- `backend/.env.example`: identical in all three repositories.
- `frontend/package.json`: identical in Yemen Universities Student System and AcademicOS.
- Root `package.json`: identical in Yemen Universities Student System and AcademicOS; Al-Manar's root manifest is a shorter variant.

These matches establish substantial copied/shared repository content. They do not, by themselves, establish whether the repositories are intended forks, historical copies, parallel deployments, or distinct products. No repository was renamed, archived, deleted, or merged during this audit.

## Security and data-handling findings

### High-priority exposed credentials in documentation

The tracked `ALMANAR_PROJECT_CONTEXT.md` contains hard-coded authentication bypass information and default account credentials. The file is present in all three academic-system repositories listed above. Treat any still-valid values as compromised. Rotate or revoke them, inspect the relevant authentication implementation and deployment environments, and remove the exposed material from tracked documentation and Git history through an approved remediation process.

### Potential private Web Push key exposure

The tracked `backend/.env.example` in the same three repositories contains a populated `PRIVATE_VAPID_KEY` field rather than a placeholder. Treat it as potentially compromised until verified. If it corresponds to an active key pair, rotate the private key and reissue the associated public key/configuration as appropriate. Do not publish the private value in documentation or issue comments.

These findings are recorded without reproducing the credential values. This audit did not rotate credentials, change environment configuration, rewrite Git history, or modify production systems.

### CampusOS database encryption status

The declared dependencies include `sqflite` and `flutter_secure_storage`, but do not include SQLCipher. The repository's own architecture guidance states that the SQLite database file is not encrypted at rest. Secure storage protects selected secrets; it does not encrypt the SQLite database. The README summary has been corrected to avoid describing the database itself as encrypted or secure.

### CipherSphere security scope

CipherSphere demonstrates cryptographic concepts, including classical ciphers and AES/DES-related operations. The repository does not provide evidence of an independent cryptographic audit. Classical ciphers and DES are not suitable for protecting real information. The README now states the educational scope and warns against relying on the application to protect confidential data.

## Licensing status

No `LICENSE` file was found in the five project repositories during the root-level review. Existing README claims of ISC or MIT licensing were therefore not treated as verified legal licensing terms. The affected README changes clarify the absence of a license file; they do not create a license, grant rights, or alter third-party terms.

Before public redistribution or external reuse, the repository owner should establish the intended license and verify third-party notices and contributor rights. Do not add a license without an explicit ownership decision.

## Documentation pull requests

The following documentation-only changes are open as draft pull requests and target `main`:

- [.github PR #1](https://github.com/Alosimi-Education-Technology/.github/pull/1) — organization brand guide and profile.
- [Al-Manar PR #4](https://github.com/Alosimi-Education-Technology/almanar-college-portal/pull/4) — ecosystem attribution and license-status clarification.
- [Yemen Universities PR #2](https://github.com/Alosimi-Education-Technology/yemen-universities-student-system/pull/2) — ecosystem attribution and license-status clarification.
- [AcademicOS PR #1](https://github.com/Alosimi-Education-Technology/AcademicOS/pull/1) — ecosystem attribution and license-status clarification.
- [CampusOS PR #1](https://github.com/Alosimi-Education-Technology/CampusOS/pull/1) — ecosystem attribution and database-security wording correction.
- [CipherSphere PR #1](https://github.com/Alosimi-Education-Technology/CipherSphere/pull/1) — ecosystem attribution, license-status clarification, and educational security limitations.

No pull request was merged as part of this audit.

## Validation boundaries

The review inspected repository metadata, root contents, selected READMEs, package manifests, architecture/context documents, selected Flutter tests and project structure, branch listings, and pull-request metadata. It did not execute builds, run test suites, perform penetration testing, validate production deployments, inspect every source file, or verify live credentials. A tracked test-output file in CampusOS records one test result, but it is not evidence that the complete current test suite passes.

## Required follow-up before declaring the portfolio fully documented

1. Rotate/revoke any still-valid credentials exposed in the Al-Manar project context document.
2. Verify and rotate the potentially exposed Web Push private key.
3. Decide whether Al-Manar College Portal, Yemen Universities Student System, and AcademicOS are distinct products, forks, or historical copies; document their canonical ownership and deployment boundaries.
4. Establish the intended license for each project and verify third-party notices before adding any license file.
5. Run reproducible builds and full test suites for each project on the intended supported platforms.
6. Review source-level API behavior, authentication, authorization, database migrations, and deployment configuration before making security or production-readiness claims.

---

**Attribution:** Part of the M.GH.AL Technology Ecosystem.  
**Developed and maintained by:** Mohammed Ghaleb Alaosimi.
