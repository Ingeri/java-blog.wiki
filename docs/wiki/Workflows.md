# Reader, Editor, and Admin Workflows

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Reader

1. Browse the public story list at `/posts` and open a story at `/post?slug=...`.
2. Register or sign in to like a story, add a comment, or follow its editor. These POST actions require a valid session CSRF token.
3. Open `/following` to see followed active editors and their visible published-story counts. This page is restricted to the `user` role.
4. Open `/notifications` to view notices. Use **Mark all read** to mark the signed-in account's inbox read.
5. Submit the public `/contact` form to create a message for the admin inbox.

The public story queries include only `blog_status = 'live'` and `is_visible = TRUE`; visible comments are shown on the story page. Interactions are implemented in [`PostServlet`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/controller/PostServlet.java), while follows are displayed by [`FollowingServlet`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/controller/FollowingServlet.java).

Likes toggle on repeated submissions. A reader can follow an editor from a story by that editor; the follow is stored once for the reader/editor pair. The current UI and servlet provide no unfollow action. The `/following` page lists followed active editors but does not provide a story feed or follow-management controls.

New comments are shown only while visible. The admin moderation screen can hide or restore them. A signed-in account may submit an empty/overlong comment POST, but the servlet ignores invalid comment text rather than saving it. The contact form accepts messages without requiring an account.

## Editor

1. Sign in with an account whose role is `editor`; an admin can also open `/editor`.
2. Create a story with a title, short description, and body. A category is optional and must already exist.
3. Choose **Save draft** or **Publish story**. The title is converted into a unique URL slug.
4. Edit stories listed in the studio. The editor query and update operations restrict a story to its author ID.
5. Review story reads, likes, visible comments, recent comments, and active subscribers on the studio page.

Followers are notified when a story transitions from a non-live state to live. Editing a story that is already live does not trigger that first-publication notification. See [`EditorServlet`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/controller/EditorServlet.java) and [`editor.jsp`](https://github.com/Ingeri/java-blog/blob/main/src/main/webapp/WEB-INF/views/editor.jsp).

Titles are reduced to lowercase ASCII letters and digits separated by hyphens to form slugs; collisions receive a numeric suffix. The editor form requires a title, short description, and body, with limits enforced in the servlet as well as the form. Choosing an empty category leaves the story uncategorized. The dashboard queries are bounded: engagement shows up to 200 stories, recent comments up to 100, and subscribers up to 200.

## Admin

The `/admin` desk requires the `admin` role. It provides:

- **People:** promote a reader to editor, change an editor back to reader, suspend/reactivate non-admin accounts. The current admin and all admin-role accounts are excluded from these actions.
- **Stories:** hide or restore story visibility. The admin screen does not expose story editing or deletion.
- **Comments:** hide or restore comments.
- **Logins:** review recent successful sign-ins.
- **Contact:** review submitted messages and mark them resolved.
- **Categories:** create unique category names for editor story forms.
- **Overview:** counts for users, stories, comments, and today's successful logins.

Admin data and actions are handled by [`AdminServlet`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/controller/AdminServlet.java) and rendered in [`admin.jsp`](https://github.com/Ingeri/java-blog/blob/main/src/main/webapp/WEB-INF/views/admin.jsp). The admin list queries are limited to the most recent 200 rows for users, stories, comments, logins, and contact messages.

Every admin change is a POST with the session CSRF token. Story and comment moderation changes visibility rather than deleting the record. Account role changes only switch between `user` and `editor`; account activation changes only non-admin accounts, and the current admin cannot alter their own account through these controls. Admins also receive application notifications for account registrations, successful logins, contact messages, story publication, likes, and comments, excluding the acting admin where applicable.
