# readme

## What the repo is:

This repo contains my files and work from Lab 4, including a Python and Docker application. The lab works through managing software dependencies and creating safeguards to ensure nothing vulnerable can be merged into the main branch.

## Supply chain controls mapped to week 8 slides:

Pinning vs. Floating Dependencies:

    Pinned depencency versions
    Hashed lock file
    Digest pinned Docker base image

GitHub Dependency Security Tools:

    Dependency graph
    Dependabot alerts
    Dependabot security upadates
    Weekly Dependabot updates
    Secret Scanning
    Push Protection

Dependency Confusion & Supply Chain Attacks

    Hash verification
    Dependency pinning

Securing Dependencies in GitHub Actions

    Full commit SHA pinning

Software Bill of Materials (SBOM)

    Syft SBOM generation
    SPDX / CycloneDX
    Github SBOM export

Integrating Dependency Scanning into CI/CD

    Trivy scan
    Pip-audit
    Branch proterction
    Status checks
    Required pull requests
    Required conversation resolution

GitHub's Dependency Review Action

    Dependency review on PR's
    Vulnerability checks
    
## How to reproduce the vulnerable-PR demo

-create test branch
-change the versions on Flash and Werkzeug to 2.0.0
-generate hashed lock file
-commit and push
-open pull request
-check the dependency review and pip-audit for failure
-close and do not merge
