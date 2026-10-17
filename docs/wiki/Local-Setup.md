# Local Setup and Configuration

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Prerequisites

- JDK 17
- Maven
- MySQL and the `mysql` command-line client
- Tomcat 10.1 or newer to run the WAR

The Java version and packaging are defined in [`pom.xml`](https://github.com/Ingeri/java-blog/blob/main/pom.xml). MySQL Connector/J is included as an application dependency.

## Create a fresh database

Run the following from the application repository root. The MySQL account must be allowed to create the `blog_db` database and its tables:

```sh
mysql -u "$DB_USER" -p < db/schema.sql
```

Here, `DB_USER` is a shell variable used by the MySQL client. The `-p` option prompts for the MySQL password; it does not put a password in shell history. Do not use this fresh-database command as a substitute for applying changes to an existing database; see [Database schema and migrations](Database-and-Migrations.md).

## Application settings

`DBConnection` reads each setting from the process environment first, then a Java system property of the same name. The source currently also contains fallback database settings; do not rely on them. Explicitly configure all three database values for every deployment:

| Setting | Purpose |
| --- | --- |
| `DB_URL` | JDBC URL, including host, port, and database name |
| `DB_USER` | MySQL account used by the application |
| `DB_PASSWORD` | Password for that account |
| `ADMIN_EMAIL` | Email address eligible for first-administrator bootstrap during registration |

For local MySQL without TLS, the README gives this URL format:

```text
jdbc:mysql://127.0.0.1:3306/blog_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
```

`ADMIN_EMAIL` is read by `AuthServlet` from the environment, with a Java system-property fallback. The first account matching it is assigned `admin` only when the database has no admin account yet. A regular account otherwise starts with the `user` role; administrators can later promote a reader to editor.

## Shell versus Tomcat service

Shell exports affect programs launched from that shell, such as `mysql`; they do not automatically change the environment of an already-running Tomcat system service. For a systemd-managed Tomcat 11 installation, the repository README uses `tomcat11`. Create a root-owned environment file, put the four settings in it, and reference it from a service override:

```sh
sudo install -m 600 /dev/null /etc/tomcat11/java-blog.env
sudoedit /etc/tomcat11/java-blog.env
sudo systemctl edit tomcat11
```

Add this to the systemd override:

```ini
[Service]
EnvironmentFile=/etc/tomcat11/java-blog.env
```

In the environment file, use `KEY=value` lines and substitute deployment-specific values without committing the file. Then reload systemd and restart Tomcat:

```sh
sudo systemctl daemon-reload
sudo systemctl restart tomcat11
```

Service names and paths vary by operating system and Tomcat package. Configure the equivalent environment mechanism for the service that actually runs Tomcat. Never put real passwords in tracked files, wiki examples, or command history.

## Database account boundaries

The account that runs `db/schema.sql` needs permission to create the database and tables. The running application issues `SELECT`, `INSERT`, `UPDATE`, and `DELETE` statements against its tables; it does not create or alter the schema at startup. Use a dedicated runtime account with only the permissions needed for those operations, and use a separate privileged account for schema creation and migrations.

The `mysql -u "$DB_USER" -p` command uses the shell's `DB_USER` value and prompts for the password. That shell value is independent of Tomcat's service environment. If either the database CLI or application cannot connect, first verify which process has received which settings; see [Troubleshooting](Troubleshooting.md).
