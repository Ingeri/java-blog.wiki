# Papertrail Blog

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

Papertrail Blog is a Java Jakarta Servlet/JSP application packaged as a Maven WAR. It uses MySQL for accounts, stories, comments, follows, notifications, and administration data. This wiki describes the implementation in the [`Ingeri/java-blog` source repository](https://github.com/Ingeri/java-blog), not behavior beyond what that code and schema establish.

## Pages

- [Architecture and request flow](Architecture.md)
- [Local setup and configuration](Local-Setup.md)
- [Database schema and migrations](Database-and-Migrations.md)
- [Authentication, roles, and permissions](Authentication-and-Permissions.md)
- [Reader, editor, and admin workflows](Workflows.md)
- [Build, deploy, and run](Build-Deploy-Run.md)
- [Troubleshooting](Troubleshooting.md)
- [Contributing and testing](Contributing-and-Testing.md)

For the canonical application setup and deployment notes, see the [source README](https://github.com/Ingeri/java-blog/blob/main/README.md). Where this wiki differs, it follows the current source and migration files; in particular, follow the migration order documented on the [database page](Database-and-Migrations.md), not the duplicated command in the README.

## Start here

- New to the project: read [Architecture and request flow](Architecture.md), then [Local setup and configuration](Local-Setup.md).
- Working with data: use [Database schema and migrations](Database-and-Migrations.md) before changing SQL.
- Checking access: consult [Authentication, roles, and permissions](Authentication-and-Permissions.md) before changing a route or form.
- Running or contributing: see [Build, deploy, and run](Build-Deploy-Run.md) and [Contributing and testing](Contributing-and-Testing.md).

This checkout has no separate application tests or automated migration runner. The [testing guide](Contributing-and-Testing.md) describes the build check and its limits.
