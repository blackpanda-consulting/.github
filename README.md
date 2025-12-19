# Black Panda

Black Panda is the official engineering organization for **BlackPanda LLC**.  
These repositories exist to design, build, and operate production-grade software under strict, enforced engineering standards.

This is not an experimental workspace. Every repository is expected to meet professional, auditable, and security-conscious engineering requirements from day one.

---

## Purpose

Black Panda repositories are used to:

- Deliver production-ready systems for clients and internal operations  
- Enforce uniform engineering standards across all teams and vendors  
- Maintain long-term code quality, security, and maintainability  
- Enable predictable, scalable collaboration  

---

## Global Standards (Mandatory)

All Black Panda repositories **must** comply with the Global Standards defined in the `gitStandards` repository.

These standards are authoritative and non-optional.

### Scope of Standards

- **Code Style & Engineering Standards**  
  Rules governing readability, architecture, testing, security, performance, and automation.

- **Branching Strategy**  
  A strict Git workflow ensuring stability, clean history, and controlled change flow.

- **Code Review Guidelines**  
  Required review practices to verify correctness, clarity, and risk management.

Any deviation from these standards requires explicit documentation and engineering leadership approval.

---

## Branching Model

All repositories follow a single, uniform Git branching strategy.

### Core Rules

- `main` is always stable and deployable  
- No direct pushes to protected branches  
- All changes flow through Pull Requests  
- Feature, fix, and hotfix branches are short-lived  
- Squash-and-merge is required to maintain a linear history  

This model applies equally to internal engineers and external vendors.

Refer to the official **Branching Strategy** document for complete details.

---

## Engineering Principles

Black Panda engineering is governed by non-negotiable principles:

- Clarity over cleverness  
- Consistency across the codebase  
- Explicit and contextual error handling  
- Strong input validation at system boundaries  
- Secure-by-default design  
- Automation over manual enforcement  

Readable, testable, and auditable systems are the standard.

---

## Security Posture

Security is enforced at every layer of the stack.

- No secrets committed to version control  
- Mandatory input validation and sanitization  
- Industry-standard authentication and authorization  
- Encrypted data in transit and at rest  
- Dependency vulnerability scanning  
- CI/CD security gates  

Security violations are treated as defects.

---

## Testing & Quality

Quality is enforced, not negotiated.

- Tests are required for all new code  
- Minimum 80% unit test coverage  
- Deterministic, isolated, non-flaky tests only  
- Regression tests required for all bug fixes  
- CI must pass before any merge  

Code without tests is incomplete.

---

## Automation & Enforcement

Every Black Panda repository must include:

- Automated linting and formatting  
- Pre-commit hooks  
- CI pipelines enforcing:
  - Linting
  - Formatting
  - Unit and integration tests
  - Security scans
  - Build verification  

Automation blocks non-compliant code before human review begins.

---

## Vendors & External Contributors

External contributors are held to the same standards as internal teams.

There are no reduced requirements.

All contributors must:

- Follow the official branching strategy  
- Adhere to coding and security standards  
- Pass all automated checks  
- Participate in code review  

Non-compliance blocks delivery.

---

## Repository Requirements

Every Black Panda repository must include:

- A clear README describing purpose and setup  
- Architecture documentation for non-trivial systems  
- Environment and deployment instructions  
- Example configuration files with no secrets  

Repositories lacking documentation are considered incomplete.

---

## Authority & Enforcement

These standards are enforced by BlackPanda engineering leadership.

- Exceptions require explicit approval  
- All exceptions must be documented  
- Consistency and security override convenience  

Black Panda software is built for durability, auditability, and long-term operation.
