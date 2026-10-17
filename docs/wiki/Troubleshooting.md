# Troubleshooting

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Application cannot connect to MySQL

- Confirm MySQL is running and `DB_URL` names the reachable host, port, and `blog_db` database.
- Confirm `DB_USER` and `DB_PASSWORD` are set in the Tomcat service environment, not only in an interactive shell.
- Check that the account has access to `blog_db` and that the MySQL Connector/J dependency is present in the deployed WAR.
- `DBConnection` falls back to embedded database settings when no override is found. Explicitly provide all three `DB_*` settings; do not rely on those source fallbacks.

## Database table or column errors

For a new install, create the database with the current `db/schema.sql`. For an existing database, inspect its current schema and apply only missing migrations in order. Do not rerun an `ALTER TABLE` migration. `CREATE TABLE IF NOT EXISTS` does not bring an existing table up to date. The app does not apply migrations automatically.

## `/admin` or `/editor` redirects or returns 403

Protected pages redirect an unauthenticated request to `/login`. A signed-in account with the wrong role receives a forbidden response. Confirm the account's `user_role` and `is_active` values through an administrator or database operator. `/editor` permits `editor` and `admin`; `/admin` permits only `admin`.

## No administrator account is available

Set `ADMIN_EMAIL` in the Tomcat service environment before registration. The matching email gets admin access only if the database has no existing admin. If an admin already exists, ordinary registration does not create another admin; use the existing admin's People controls to promote a reader to editor, not admin. There is no admin-promotion action in the UI.

## POST returns 403

The application checks a session-bound CSRF token on state-changing requests. Use the form generated for the current session and submit its `csrf` field; a stale form/session or a request without the token is rejected.

## WAR returns 404 or fails to start

- Confirm the WAR is deployed to the correct Tomcat webapps directory and that its context path matches the URL. The built artifact is named `java-blog.war`, usually yielding `/java-blog/`.
- Use Tomcat 10.1 or newer. This application uses Jakarta Servlet APIs; a `javax.servlet`-based container is incompatible.
- Check the Tomcat service logs for the actual startup or request error. Service log commands and locations vary by installation.

## Story or category is not visible

Public story listings require both `blog_status = 'live'` and `is_visible = TRUE`. A draft is not public, and an admin can hide a published story. Editors can choose only categories already present in `categories`; admins create categories from the Categories tab.

## A reader cannot open `/following`

That route requires the exact `user` role. The editor and admin roles are not accepted by `FollowingServlet`, even though signed-in accounts can submit story interactions and open notifications. Check the account's role rather than assuming that every signed-in role can use every reader page.

## A follower did not receive a publication notice

The publication notice is sent to active subscribers only when the story first changes from a non-live status to `live`. Saving an already-live story again does not generate another publication notice. The notification page displays up to 200 newest entries.

## Application settings appear to be ignored

`DBConnection` checks environment variables before Java system properties. Confirm the spelling and service scope of the values, then restart the Tomcat service so it starts with the updated environment. `ADMIN_EMAIL` has the same environment-first, system-property fallback behavior during registration. The shell that runs `mysql` is not the Tomcat process.
