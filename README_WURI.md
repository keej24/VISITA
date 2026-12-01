# VISITA: Bohol Churches Information System
## WURI C1 — Representative Research Project | Evaluation source package

This is a sanitized source-code snapshot for research evaluation, not a production deployment or a live demonstration. The original repository remains unchanged.

### Contents
- `admin-dashboard/`: React/TypeScript administrative web platform and Firebase Cloud Functions.
- `mobile-app/`: Flutter mobile application, assets and platform source.
- `SYSTEM_ARCHITECTURE_DOCUMENTATION.md`: system architecture.
- `docs/`: retained functional documentation.
- Firebase rules, indexes, dependency manifests and lock files.

### Configuration and safety
Live Firebase identifiers, API keys, privileged account emails and default passwords have been removed or replaced with placeholders. Administrative provisioning routes are disabled in the evaluation copy. Maintenance, migration, seeding and deployment scripts and internal security guides have been omitted. The original architecture and functional source remain available for inspection.

To run locally, create an isolated Firebase test project with synthetic data; configure the web application using `admin-dashboard/.env.example`; generate Flutter Firebase configuration using FlutterFire and supply the new project's Android `google-services.json`. Configure server-side secrets separately if email functions are required. Never use production credentials or real user records. Review and test all access controls before deployment. Some retained documentation may describe original workflows that are deliberately disabled or omitted here.

No build, live connection or penetration test was performed on this evaluation copy. The archive is intended for source review.
