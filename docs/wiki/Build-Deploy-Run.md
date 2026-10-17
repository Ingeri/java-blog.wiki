# Build, Deploy, and Run

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Build

From the source repository root, with JDK 17 and Maven installed:

```sh
mvn clean package
```

The WAR output is `target/java-blog.war`, as defined by `pom.xml`'s `finalName`.

## Prepare MySQL

For a new database, use the steps in [Local setup and configuration](Local-Setup.md) to execute `db/schema.sql`. For an existing database, back it up and follow the exact [migration order](Database-and-Migrations.md). Ensure Tomcat's service environment has `DB_URL`, `DB_USER`, and `DB_PASSWORD`; shell-only exports do not configure the service.

## Deploy on a systemd Tomcat 11 installation

The repository README gives this example for a Tomcat 11 installation using `/var/lib/tomcat11/webapps`:

```sh
sudo cp target/java-blog.war /var/lib/tomcat11/webapps/
sudo systemctl restart tomcat11
```

Tomcat 10.1 or newer is required by the project's Jakarta Servlet API. The service name and deployment directory depend on the installation; use the matching service and webapps directory on your host.

With the default WAR name and Tomcat context naming, open:

```text
http://localhost:8080/java-blog/
```

The welcome-file list sends the root context request to `/posts`. Verify that the Tomcat service has the database settings and that MySQL is reachable from the service host. The app does not run schema migrations at startup.

## Deployment checklist

1. Build the WAR from the application source checkout and confirm `target/java-blog.war` exists.
2. Create a fresh database from `db/schema.sql`, or back up and migrate an existing database using only its unapplied migrations.
3. Configure `DB_URL`, `DB_USER`, `DB_PASSWORD`, and (before first-admin registration) `ADMIN_EMAIL` in the Tomcat service environment.
4. Copy the WAR to the target Tomcat installation's webapps directory and restart the matching service.
5. Open the context URL and check a public page; then sign in with a role appropriate for any protected workflow being verified.

This is a manual deployment sequence, not a checked-in deployment script. The repository does not specify TLS termination, reverse-proxy configuration, production service hardening, or a universal Tomcat installation path.
