# Mobile Hackathon Guides

A reusable, accuracy-reviewed toolkit for turning an idea into a focused, demoable product during a 48–72 hour hackathon. The guides emphasize observable acceptance, a narrow golden path, safe agent collaboration, and a repeatable demo rather than production-scale scope.

> **Last reviewed: 2026-07-24.** Workflow and product-scoping advice is relatively stable. Tool commands, SDK support, agent permissions, mobile distribution paths, platform APIs, and app-store policies are time-sensitive and must be rechecked before each event and release.

## Which document should I use?

- Start with the [Hackathon Master Playbook](./hackathon-master-playbook-v3.md) when the idea or build platform is still open, the project may be web/desktop/cross-platform, or you want the complete research → plan → execute → review → ship loop.
- Use the [Android-first Mobile App Kickstart](./MOBILE_APP_KICKSTART.md) when the product depends on Android-native capabilities, Compose or Compose Multiplatform, sensitive device data, roles/default handlers, restricted permissions, background components, or Google Play policy.
- If both apply, run the general playbook's research and idea-brief stages first. Then use the mobile kickoff to validate Android feasibility and policy, approve the product contract and architecture, define the risk spike, and build the vertical slice. Return to the general playbook for demo hardening and the authorized ship checklist.

In short: **platform undecided or broadly applicable → general playbook; Android-native or policy-heavy → mobile kickoff; Android hackathon from scratch → use both in that order.**

## Maintenance boundary

Treat the gate sequence, golden-path discipline, explicit ownership, least-privilege secret handling, and evidence-based review as reusable workflow guidance. Treat named libraries, CLI syntax, SDK/toolchain compatibility, agent/runtime behavior, permissions, distribution routes, and store policy as volatile. The guides link to primary documentation where those claims materially affect a build; verify those sources again when starting a project and immediately before release.

## License and attribution

Unless otherwise noted, the repository contents are licensed under the [Creative Commons Attribution 4.0 International License](./LICENSE). You may share and adapt the material for any purpose, provided you give appropriate credit, link to the license, and indicate whether changes were made.

Suggested attribution: “Mobile Hackathon Guides by Arpit Agarwal, licensed under CC BY 4.0.”
