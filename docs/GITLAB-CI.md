# GitLab CI/CD Security Integration - csbrainai

> **Retired 2026-08-12.** This document preserves the historical GitLab scanner
> design. The GitHub mirror workflow and `.gitlab-ci.yml` were removed, and the
> GitHub-to-GitLab webhook was deactivated. Current GitLab project, pipeline,
> artifact, and credential state was not authenticated during retirement. Do
> not treat the sections below as an active integration. See
> [`RETIREMENT-2026-08-12.md`](./RETIREMENT-2026-08-12.md).

Historically, the repository mirrored to
`gitlab.com/razonin4k/csbrainai-ci` for security scanning.

## Historical pipeline scoping

The removed source configured a global `workflow:rules` constraint for commits
to `main`.

## Historical scanner configuration

### 1. SAST (Static Application Security Testing)
- **Purpose:** Analyzes the source code statically to identify vulnerability patterns, security flaws, and code quality weaknesses before deployment.
- **Template:** `Jobs/SAST.gitlab-ci.yml`

### 2. Secret Detection
- **Purpose:** Scans the repository files and commit history to detect accidentally exposed API keys, private tokens, passwords, and other credentials, preventing leaks.
- **Template:** `Jobs/Secret-Detection.gitlab-ci.yml`

### 3. Dependency Scanning
- **Purpose:** Evaluates project dependencies (e.g. `package.json`, lockfiles) to identify third-party packages with known vulnerabilities (CVEs) and warns of needed updates.
- **Template:** `Jobs/Dependency-Scanning.v2.gitlab-ci.yml`

### 4. DAST (Dynamic Application Security Testing)
- **Purpose:** Runs dynamic vulnerability scans against the deployed application's staging/preview URL to check for live runtime vulnerabilities (such as XSS, SQLi, and configuration flaws).
- **Historical target URL (unavailable):**
  `https://csbrainai-git-main-razs-projects-29d4f2e6.vercel.app`
- **Historical trigger rule:** manual only.
- **Template:** `DAST.gitlab-ci.yml`
