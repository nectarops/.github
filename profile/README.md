# NectarOps

**Open, self-hosted infrastructure for small and medium-sized teams.**

NectarOps builds focused infrastructure tools that are straightforward to run,
inspect, and own. We favor small operational surfaces, explicit behavior, and
self-hosting without hosted accounts, node-count licenses, telemetry
requirements, or paid feature gates.

## Nectar

[Nectar](https://github.com/nectarops/nectar) is a free, self-hosted Docker
Swarm control plane. It combines a Go backend with an embedded React interface
for installing a Manager, inspecting a real Swarm cluster, and deploying
versioned container images behind Traefik with automatic Let's Encrypt HTTPS.

Current capabilities include:

- safe Docker Engine installation and Swarm initialization on Ubuntu and Debian;
- live Manager, Engine, and cluster inspection;
- a protected owner bootstrap flow and SQLite-backed state;
- explicit, versioned service deployments with rolling updates and rollback;
- on-demand Traefik routing and automatic HTTPS; and
- a reproducible, single-binary application build.

> **Project status:** Nectar is in early alpha. The core installation,
> inspection, and deployment path works, but it is not yet a mature production
> control plane. Review the project's
> [README](https://github.com/nectarops/nectar#readme) and
> [roadmap](https://github.com/nectarops/nectar/blob/main/ROADMAP.md) before
> deploying it.

## Get involved

- Explore the [Nectar repository](https://github.com/nectarops/nectar).
- Read the project's contribution guide before proposing a large change.
- Use issues for reproducible bugs and focused feature proposals after checking
  the documentation and existing reports.

Security vulnerabilities must not be posted publicly. Follow the affected
repository's security policy and contact its maintainers privately.
