# Database Schema and Migrations

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Current schema

The canonical fresh-install schema is [`db/schema.sql`](https://github.com/Ingeri/java-blog/blob/main/db/schema.sql). It creates the `blog_db` database and these InnoDB tables:

| Table | Purpose and key relationships |
| --- | --- |
| `users` | Account name, unique email, password hash, role, active flag, and join timestamp |
| `categories` | Unique category names |
| `post` | Stories, optional author and category, unique slug, draft/live status, visibility, timestamps, and engagement counters |
| `subscription` | Reader-to-editor follows, keyed by the user/editor pair |
| `likes` | User-to-story likes, keyed by the user/story pair |
| `comment` | Comments linked to users and stories, with visibility and creation time |
| `notification` | Per-recipient inbox entries, optional actor, read state, text, link, and timestamp |
| `login` | Successful sign-ins, time, and remote IP address |
| `contact_message` | Submitted name, email, subject, message, submission time, and resolved state |

Foreign keys generally cascade dependent likes, comments, follows, notifications, and login rows when their parent is deleted. Post authors/categories and notification actors use `SET NULL`; deleting a user therefore preserves those records where defined by the schema.

## Keys, indexes, and lifecycle

- `users.email`, `categories.name`, and `post.slug` are unique. User names are not declared unique.
- A story's `blog_status` is `draft` or `live`; `is_visible` independently controls whether a live story appears publicly. The schema does not define a database trigger to synchronize the `views`, `likes`, or `comments` counters; application handlers update them.
- `subscription` and `likes` use composite primary keys, preventing duplicate reader/editor follows and user/story likes.
- The schema indexes public story listing fields, post authors, notification inbox ordering, login time, comment-by-story visibility/time, and unresolved contact-message ordering.
- Removing a user cascades that user's subscriptions, likes, comments, notifications, and login rows where those foreign keys specify `ON DELETE CASCADE`. The post author's foreign key uses `SET NULL`; a category deletion similarly leaves a story with a null category.

These constraints and deletion rules are defined in [`schema.sql`](https://github.com/Ingeri/java-blog/blob/main/db/schema.sql), not in an application-level migration service.

## Fresh database

For a new database, run `db/schema.sql` once as a MySQL account with the required database and table privileges. The current schema already includes the columns and contact-message table introduced by the checked-in migrations. Do not run the historical migration files on top of a fresh database created from this current schema.

## Existing database migration order

Back up the database first. Apply only migrations that have not already been applied, in this order:

1. [`20261016_add_post_author_id.sql`](https://github.com/Ingeri/java-blog/blob/main/db/migrations/20261016_add_post_author_id.sql) adds the post author column, index, and foreign key.
2. [`20261017_account_dashboard_schema.sql`](https://github.com/Ingeri/java-blog/blob/main/db/migrations/20261017_account_dashboard_schema.sql) adds `users.is_active`, `notification.actor_id`, `login.ip_address`, and `post.updated_at`.
3. [`20261017_admin_contact_message.sql`](https://github.com/Ingeri/java-blog/blob/main/db/migrations/20261017_admin_contact_message.sql) creates `contact_message` if missing.
4. [`20261017_notification_created_at.sql`](https://github.com/Ingeri/java-blog/blob/main/db/migrations/20261017_notification_created_at.sql) adds `notification.created_at`.

For each unapplied file, from the application repository root, use the corresponding command:

```sh
mysql -u "$DB_USER" -p blog_db < db/migrations/20261016_add_post_author_id.sql
mysql -u "$DB_USER" -p blog_db < db/migrations/20261017_account_dashboard_schema.sql
mysql -u "$DB_USER" -p blog_db < db/migrations/20261017_admin_contact_message.sql
mysql -u "$DB_USER" -p blog_db < db/migrations/20261017_notification_created_at.sql
```

These files are ordered schema changes, not a migration framework: there is no migration-history table or automatic migration runner in the repository. The `ALTER TABLE` statements are not repeatable and can fail if run twice or against a schema with different prior changes. Record applied migrations in your deployment process and inspect the database before choosing which files remain.

The sequence assumes the older schema already contains the base `users`, `post`, `notification`, and `login` tables, and that each preceding migration has completed before the next one. The first migration references `users`; the account/dashboard migration alters four existing tables; the final migration alters `notification`. If the actual database is older, customized, or only partly migrated, compare its columns, keys, and indexes with both the migration statements and current schema before applying anything. These SQL files do not provide conditional guards for their `ALTER TABLE` operations.

## Important `IF NOT EXISTS` behavior

`CREATE TABLE IF NOT EXISTS` prevents an error when a table already exists; it does **not** compare or update that existing table's columns, indexes, or constraints. Likewise, the database-level clause in `schema.sql` does not migrate existing tables. Use the ordered migration procedure for an existing database, and verify that its starting schema matches the assumptions of those migrations.
