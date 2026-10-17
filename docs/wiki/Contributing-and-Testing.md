# Contributing and Testing

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Before changing code

Read the relevant servlet, JSP, schema, and migration before changing behavior. Keep route permissions and CSRF checks aligned with the owning servlet. For schema changes, update the fresh-install schema and add a one-time migration for existing databases; describe its order and starting-schema assumptions.

Implementation entry points include [`src/main/java/com/blog/controller`](https://github.com/Ingeri/java-blog/tree/main/src/main/java/com/blog/controller), [`src/main/webapp/WEB-INF/views`](https://github.com/Ingeri/java-blog/tree/main/src/main/webapp/WEB-INF/views), and [`db`](https://github.com/Ingeri/java-blog/tree/main/db).

## Build and test status

The repository currently has no `src/test` test sources and `pom.xml` declares no test framework. The available Maven build check is:

```sh
mvn clean package
```

This verifies compilation and WAR packaging, but it does not provide automated behavioral coverage for routes, roles, database operations, or JSP rendering.

## Manual verification

When changing an application workflow, use a disposable local database and the matching current schema. Check the affected route with the relevant account role, and verify both allowed and denied access. For schema changes, test a fresh database from `db/schema.sql` and an existing database migrated once in order. Do not use real personal data or production credentials in test fixtures or bug reports.

The repository contains no documented CI test workflow or contribution guide beyond its README and project files. New automated test coverage and a repeatable CI test command remain open project improvements.

## Suggested change checklist

- For a route or form change, verify the unauthenticated, reader, editor, and admin cases that apply; include both permitted and denied actions.
- For story or account changes, confirm the owning servlet enforces permissions server-side rather than relying only on a hidden link or form control.
- For a database change, keep `db/schema.sql` aligned with the new-install schema and provide a migration for an existing installation. Document whether it can safely be repeated; the current migration files generally cannot.
- For a documentation change, link to the owning controller, view, schema, or migration and avoid claiming runtime behavior that has not been verified.

These are review suggestions based on the current architecture, not an existing enforced pull-request template or CI policy.
