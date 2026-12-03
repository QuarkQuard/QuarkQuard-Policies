# QuarkQuard Policies

A central collection of governance documents, contribution rules, and reusable templates for projects maintained under the QuarkQuard ecosystem.

This repository provides shared policy references and starting points. It does not replace the legal, security, or contribution documents that must be published in each individual project. Each project remains responsible for maintaining its own `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, and any other documents required by its needs.

## Repository contents

### Root documents

- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — community standards and the process for reporting conduct concerns.
- [`CODE_OF_CONDUCT_CONTACT.md`](CODE_OF_CONDUCT_CONTACT.md) — contact details for Code of Conduct reports. Replace the placeholder with a monitored address before publishing.
- [`DCO.md`](DCO.md) — Developer Certificate of Origin (DCO) 1.1 and commit sign-off instructions.

### Templates

The [`TEMPLATE/`](TEMPLATE/) directory contains reusable starting points:

- `CHANGELOG.template.md` — a changelog structure based on Keep a Changelog.
- `CONTRIBUTING.template.md` — contribution workflow and DCO guidance.
- `LICENSE.template.md` — an Apache License 2.0 template. Verify the copyright holder and year, and use the complete official license text.
- `POLICY.template.md` — a general project policy template covering licensing, forks, branding, and project maintenance.
- `SECURITY.template.md` — a security reporting policy template.
- `gitignore.godot`, `gitignore.kotlin`, and `gitignore.rust` — language or platform-specific ignore-file starting points.

Templates are examples, not automatically applicable policies. Review and adapt each file to the project's actual architecture, license, release process, and support capabilities. Remove all placeholders before publication.

## Licensing

A license must be selected separately for each project. Do not assume that all projects in the ecosystem use the same license.

The license file distributed with a particular project version governs that version. This repository does not override or retroactively change the license terms attached to code already published elsewhere.

## Changing a project's license

A copyright holder may choose a different license for future versions only to the extent that they hold the necessary rights to do so. A change for future releases does not, by itself, revoke permissions already granted for earlier releases.

A person cannot unilaterally relicense code or other material for which they do not hold the necessary rights.

## Forks and project identity

Forking, modifying, and redistributing a project are permitted only within the terms of the license applicable to the relevant version.

Copyright and license permissions for code are separate from trademark, name, and logo permissions. A code license does not automatically grant permission to use a project's name or logo in a way that suggests official endorsement, ownership, or affiliation.

## Publication checklist

Before publishing policy documents in an individual project, verify that:

- the project's `LICENSE` contains the complete text of the selected license;
- the README identifies the same license;
- `CONTRIBUTING.md` accurately describes the project's contribution process and any DCO requirement;
- `CODE_OF_CONDUCT.md` provides a working reporting route;
- `SECURITY.md` provides a monitored security contact or uses GitHub's private vulnerability reporting feature, if enabled;
- all links point to the intended, existing resources;
- version numbers, dates, project names, and contact details are current;
- no unresolved placeholders remain.

## Resolving document conflicts

For the licensing terms of a particular code release, consult the `LICENSE` distributed with that release. A central policy repository cannot independently change the terms under which an earlier version was published.

## Languages

The main `README.md` is maintained in English. A Russian translation is available in [`README-RU.md`](README-RU.md). Other repository documents and templates are maintained in English.
