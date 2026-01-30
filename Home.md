# Villanova Vulnerability Management Process

## Villanova Vulnerability Management Team (VMT)

The **Villanova Vulnerability Management Team (VMT)** is responsible for coordinating the process of evaluating, fixing, and disclosing security vulnerabilities reported by members of the [Villanova Community](https://forum.villanova.ai/?_gl=1*12aupwr*_ga*NzIzOTg1NTkwLjE3Njk3Njc5MDQ.*_ga_CLVFS2GLBZ*czE3Njk3Njc5MDQkbzEkZzEkdDE3Njk3NzExMzIkajU1JGwwJGgw*_ga_GMQV167FED*czE3Njk3Njc5MDUkbzEkZzEkdDE3Njk3NzExMzIkajU1JGwwJGgw).

Members of the VMT are part of the **Engineering Team** at [Villanova.ai](https://villanova.ai/), the organization that manages and coordinates the development of the Villanova project.  
Membership of this team is intentionally limited to a small number of people to ensure confidentiality, efficiency, and consistency in vulnerability handling.

---

## Supported Versions

The VMT coordinates patches fixing vulnerabilities in:

- All **supported stable branches** of Villanova
- The **master branch** (next version currently under development)

Unsupported or end-of-life versions may be referenced for informational purposes but will not receive fixes.

---

## Process

Each reported security vulnerability is assigned to a **VMT coordinator**, who is responsible for leading the fixing and disclosure process and acting as the primary point of contact for the reporter.

The process follows the steps outlined below.

---

## 1. Reception

Security vulnerability reports **must be sent via private email** to:

**info@villanova.ai**  
*(preferably encrypted using a PGP public key, if available)*

Reporters should use the following template and ensure all relevant sections are completed before submission.

### Vulnerability Report Template
---
DESCRIPTION:
A clear and concise description of the vulnerability.

TO REPRODUCE:
Steps required to reproduce the issue.

EXPECTED BEHAVIOR:
A clear description of the expected behavior.

DETAILS:

Affected Component: (e.g. API, UI, Scheduler, Storage)

Environment / Platform: (e.g. Cloud, On-prem, Container, Hypervisor)

Version: (e.g. 1.4.2)

---
ADDITIONAL CONTEXT:
Any additional information such as logs, screenshots, or references.
---

## 2. Validation

Upon reception, the VMT will:

1. Confirm the validity of the report  
2. Assign an internal tracking ticket  
3. Coordinate with the core development team to assess impact and determine affected components and branches  

The reporter may be contacted to request further clarification or additional information.

Once validated, the issue is treated as a **potential security risk**.

### Responsible Disclosure

The reporter will be asked **not to publicly disclose** any information regarding the vulnerability until an official **Villanova Security Advisory** is published.

This includes, but is not limited to:
- Public mailing lists
- Issue trackers
- Code review systems
- Forums or social media

Vulnerability reporters retain final control over disclosure. If the reporter is not comfortable with this process, their preferred disclosure terms will prevail.

### Non-Critical Vulnerabilities

For lower-risk vulnerabilities or issues that are more suitable for future releases, the VMT may recommend re-submitting the report through standard GitHub channels as a non-critical bug or feature request.

---

## 3. Patch Development

### Private Vulnerability Reports

- All communication is coordinated through the VMT
- Fixes are developed as patches for:
  - The master branch
  - Any affected supported stable branches
- Patches are evaluated internally only

### Public / Non-Critical Vulnerabilities

- Once re-submitted through GitHub, patches may be proposed publicly
- Contributions from both Villanova developers and community members are welcome
- Standard contribution and review guidelines apply

---

## 4. Patch Review

### Private Reports

- Core development reviewers evaluate the proposed patch
- Reviewers may suggest updates or improvements
- Patches must be pre-approved internally before disclosure
- Approved patches are fast-tracked during public review at disclosure time

### Public Reports

- Villanova’s standard public code review and approval process applies

---

## 5. Draft Impact Description

While a patch is being developed, the VMT coordinator prepares a **vulnerability impact description** that will serve as the basis for the official **Villanova Security Advisory**.

The description must:

- Properly credit the reporter
- Identify affected versions (including unsupported ones)
- Accurately describe the impact, severity, and mitigation strategies

---

## 6. Disclosure

Prior to disclosure, Villanova ensures that:

- A core reviewer is available
- A stable branch maintainer is ready to assist

At the time of disclosure:

- A public issue is opened on GitHub
- Patches are immediately pushed to the master branch and supported stable branches
- Required approvals are fast-tracked

---

## 7. Publish Advisory

Shortly after patches are published (and initial tests complete), a **Villanova Security Advisory** is released through the following channels:

- As a **Known Issue** in the Villanova documentation
- As a **Solved Issue** in the Villanova Community Forum
- As a security announcement to customers and partners through official communication channels

---

## Maintenance & Patch Releases

Critical vulnerabilities affecting the Villanova core are addressed through:

- Maintenance releases for supported versions
- Patch releases when required

Villanova follows an open-source development model; however, some components or distributions may be subject to specific licensing or subscription terms.  
For additional details, please refer to the **Villanova Release Policy**.
