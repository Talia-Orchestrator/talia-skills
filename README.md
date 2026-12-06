# Talia Skills

Public, text-first Talia skill packages. Each package includes `SKILL.md` and any supporting references or assets. The repository preserves the existing specialist library; 33 skills are present in source. The guided-plan update is local source; signed catalog publication is a separate release operation.

The general shared set is `source-synthesis`, `material-organizer`, `project-brief`, and `deliverable-review`. Five product system skills remain in the desktop core and are not redistributed as marketplace skill packages.

Repository: https://github.com/Talia-Orchestrator/talia-skills

Run npm test to validate the 33 package manifests, entrypoints, and license files. Pull requests use the same secrets-free check.

Impeccable UI adds a pinned Apache-2.0 design skill and optional upstream CLI launchers. See [the package](packages/impeccable-ui/README.md) for capabilities, provenance and Talia integration boundaries.

## Categories

A skill manifest may declare an optional `category` code, for example `"category": "it-security"`. The codes and their labels are defined by the public `talia-store` packer (`RESOURCE_CATEGORIES`); validation rejects unknown codes. The store publishes categories in a separate signed index so released Talia clients keep reading the catalog unchanged.

## IT/security skills

Five skills form the IT/security set used by the `talia-agents/security-engineer` agent: `security-threat-modeling`, `security-code-review`, `security-dependency-audit`, `security-pentest` and `security-reporting`. They work without artificial limits on the user's own code, systems, test environments, CTFs and authorized engagements, verify the authorized scope before acting on third-party systems, and exclude destructive techniques, denial of service, mass attacks and detection evasion for malicious purposes. These packages are source only until the store copies, rebuilds and signs them.
