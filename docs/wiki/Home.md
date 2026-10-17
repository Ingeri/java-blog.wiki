# Papertrail Blog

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
