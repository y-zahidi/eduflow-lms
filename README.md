# EduFlow LMS Showcase

> An ASP.NET Core learning platform case study covering layered application design, identity flows, persistence, notifications, dashboards, and service verification.

![Portfolio snapshot](https://img.shields.io/badge/status-portfolio_snapshot-5cf2c1?labelColor=0a0e14)
![Private implementation](https://img.shields.io/badge/source-private-5cf2c1?labelColor=0a0e14)
![Application](https://img.shields.io/badge/application-ASP.NET_Core-5cf2c1?labelColor=0a0e14)
![Persistence](https://img.shields.io/badge/persistence-SQLite_|_EF_Core-5cf2c1?labelColor=0a0e14)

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
