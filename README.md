<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/zellige/banner-mobile-dark.svg"><source media="(max-width: 600px)" srcset="assets/zellige/banner-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zellige/banner-dark.svg"><img src="assets/zellige/banner-light.svg" width="100%" alt="eduflow-lms. A learning platform with roles, notifications, and service tests. ASP.NET Core, EF Core, SQLite."></picture>

> An ASP.NET Core learning platform case study covering layered application design, identity flows, persistence, notifications, dashboards, and service verification.

## Case file

EduFlow is an e-learning platform designed as a layered ASP.NET Core MVC application. It covers public course discovery, lesson previews, role-based administration, trainer and learner workflows, enrollment and progression, payment state, recommendations, notifications, and analytics.

This public repository is a reviewable architecture snapshot. The complete application source remains private; the README exposes the system boundaries, design decisions, selected evidence, and learning outcomes instead of presenting an incomplete source release.

## What I designed

| Area | Evidence in the project |
|:--|:--|
| **Web experience** | MVC controllers, Razor views, middleware, public catalog, and lesson previews. |
| **Identity and roles** | Authentication, authorization, role-based dashboards, lockout, password policy, and seeded demo accounts. |
| **Application behavior** | DTOs, validators, service interfaces, use-case services, recommendations, and progression workflows. |
| **Persistence** | EF Core, SQLite, repositories, data seeding, and consistent state for enrollment and payment flows. |
| **Interaction** | SignalR notifications, video-progress tracking, and learner-facing analytics. |
| **Verification** | xUnit tests around service behavior and application boundaries. |

## Architecture

![EduFlow architecture](docs/eduflow-architecture.png)

The request path is intentionally simple: the web layer receives an interaction, application services coordinate the use case, domain rules remain isolated, and infrastructure handles persistence and identity concerns. Notifications and service tests sit beside the main path without turning controllers into business-rule containers.

## Public evidence

| Artifact | What it explains |
|:--|:--|
| [`docs/eduflow-architecture.png`](docs/eduflow-architecture.png) | Compact five-layer view of the application. |
| [`code-snippets/eduflow-service-pattern.cs`](code-snippets/eduflow-service-pattern.cs) | Small illustrative service pattern. |
| [`SECURITY.md`](SECURITY.md) | Responsible handling and reporting guidance. |

## What this proves

This case study demonstrates layered backend design, explicit application boundaries, role-aware workflows, persistent state modeling, and testable service behavior. It also shows how to document a private academic implementation without publishing the entire application.

## Private implementation boundary

The complete C# and Razor source, solution files, migrations, configuration, database, and build outputs are not published. The public snapshot is intentionally limited to architecture, documentation, selected illustrative snippets, and design decisions.

## Lessons learned

1. Business rules become easier to test when they live in application services rather than controllers.
2. Identity is a system design concern: roles, lockout, password policy, seed data, and authorization must agree.
3. Enrollment, progression, payment state, and notifications require consistent persistence rules.
4. Tests at the service boundary provide faster feedback than browser-only validation.

## About

I am **Yassir Zahidi**, a security engineering student focused on detection, backend engineering, databases, and practical system design.

- Portfolio: <https://y-zahidi.github.io>
- GitHub: <https://github.com/y-zahidi>

## License

Portfolio snapshot only. See [LICENSE](LICENSE). The full implementation remains private.

---

<sub>**More software and data:** [HTMLCamp](https://github.com/y-zahidi/HTMLCamp) · [Rabat Cultural Website](https://github.com/y-zahidi/Rabat-Cultural-Website) · [FacturationPro](https://github.com/y-zahidi/FacturationPro-Enterprise) · [Water Stress Morocco](https://github.com/y-zahidi/water-stress-morocco-analytics) · [Linux MOTD Dashboard](https://github.com/y-zahidi/linux-motd-dashboard-showcase) · [everything else](https://github.com/y-zahidi)</sub>
