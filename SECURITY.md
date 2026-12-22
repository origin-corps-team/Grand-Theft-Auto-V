# Security Policy

GTA V Android Port — Security Guidelines

Security and data integrity are important parts of GTA V Android Port.

This document explains how to report security vulnerabilities, which versions receive security attention, and the security principles followed during development.

## Supported Versions

The project is currently under development.

Security support will be established as official releases become available.

| Version | Security Support |
| --- | --- |
| Development branch | Active development |
| Official releases | To be determined |
| Archived versions | No guaranteed support |

## Reporting a Vulnerability

If you discover a potential security vulnerability, report it privately rather than publishing exploit details in a public issue.

If GitHub private vulnerability reporting is enabled for this repository, use the **Report a vulnerability** option in the repository's Security tab. If that option is unavailable, contact the maintainers through an already-established private channel. Do not post sensitive vulnerability details publicly. Maintainers should enable a private reporting route before inviting security reports.

Include:

- A description of the vulnerability.
- Affected component.
- Steps required to reproduce the issue.
- Potential impact.
- Relevant logs or evidence.
- Suggested mitigation, if known.

Avoid including personal information, passwords, authentication tokens, or other confidential material.

## Security Areas

### 1. Input Validation

External input and configuration data should be validated before processing.

### 2. Asset Integrity

Downloaded and imported assets should undergo integrity checks.

### 3. Archive Safety

Archive processing should account for:

- Corrupted archives.
- Unexpected file structures.
- Path traversal risks.
- Unexpected file sizes.
- Malformed metadata.

### 4. Memory Safety

Native components should follow safe memory management practices.

Avoid:

- Invalid memory access.
- Use-after-free conditions.
- Buffer overflows.
- Unchecked allocation failures.
- Unsafe resource lifetime handling.

### 5. Dependency Security

Third-party dependencies should be reviewed for:

- Known vulnerabilities.
- Maintenance status.
- License compatibility.
- Dependency provenance.

### 6. Build and Release Integrity

Release artifacts should be validated and accompanied by checksums where applicable.

### 7. Configuration Security

Sensitive configuration values must not be committed to the repository.

Do not expose private credentials in source code, logs, screenshots, or issue reports.

## Third-Party Components

Third-party components must be obtained from legitimate sources and used in accordance with their respective licenses.

Untrusted binaries and modified executable files should not be treated as verified project components.

## Responsible Disclosure

Please allow maintainers reasonable time to investigate and address reported vulnerabilities before publicly disclosing sensitive technical details.

Security reports should focus on responsible remediation rather than exploitation.

## Scope

This policy applies to project-maintained source code, configuration systems, build infrastructure, asset-processing tools, and other maintained components.

It does not establish security guarantees for third-party software or proprietary game components outside the project's control.

## Security Philosophy

- Validate inputs.
- Verify assets.
- Protect credentials.
- Minimize unnecessary privileges.
- Maintain dependency integrity.
- Document security limitations.
- Prefer responsible disclosure.

Security is an ongoing engineering responsibility, not a one-time development milestone.
