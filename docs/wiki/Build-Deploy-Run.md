# Build, Deploy, and Run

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
