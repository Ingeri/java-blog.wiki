# Authentication, Roles, and Permissions

[Wiki Home](Home.md) · [Architecture](Architecture.md) · [Setup](Local-Setup.md) · [Database](Database-and-Migrations.md) · [Roles](Authentication-and-Permissions.md) · [Workflows](Workflows.md) · [Deploy](Build-Deploy-Run.md) · [Troubleshooting](Troubleshooting.md) · [Contributing](Contributing-and-Testing.md)

## Account and session behavior

Registration requires a name, syntactically valid email, and password of 8 to 128 characters. Emails are normalized to lowercase. Passwords are stored as salted PBKDF2-HMAC-SHA-256 hashes. Successful login requires an active account and a matching password; each successful sign-in is recorded in `login` with the request's remote address.

The session stores the account ID, display name, and role. Login rotates the session ID and creates a new CSRF token. Mutating forms submit that token as the `csrf` parameter. These behaviors are implemented in [`AuthServlet`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/controller/AuthServlet.java) and [`AppSecurity`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/util/AppSecurity.java).

## Roles

| Role | Access shown or enforced by the application |
| --- | --- |
| `user` (reader) | Public stories; authenticated story interactions; `/following`; notifications; contact form |
| `editor` | Reader capabilities available to signed-in accounts, plus `/editor` for their own stories, engagement, comments, and subscribers; notifications |
| `admin` | `/admin` management desk and `/editor`; notifications; authenticated story interactions |

The route guards are authoritative. In particular, `/following` requires the exact `user` role, while `/editor` permits `editor` and `admin`, and `/admin` requires `admin`. Admins can change reader/editor roles but the UI does not provide an operation to create another admin account.

The configured `ADMIN_EMAIL` can bootstrap the first admin: registration with that email receives `admin` only if no admin exists. The comparison is case-insensitive. A matching email does not promote an account after an admin already exists. Other new accounts receive `user`; an admin can promote one to `editor` from the People view.

After successful login or registration, the app routes `admin` to `/admin`, `editor` to `/editor`, and `user` to `/posts`. Suspended accounts are rejected at login. The role guard itself reads the role stored in the session and does not query the database on every request; therefore, an already-authenticated session should not be assumed to be revoked immediately when an administrator changes that account's status or role.

There is no password-reset route in the servlet mappings and no admin UI action for granting the `admin` role to another account. Plan account recovery and administrator succession accordingly; do not assume those operations are implemented.

## Route and method access

All paths below are relative to the deployed application context, for example `/java-blog`. Role checks apply to both GET and POST when the route supports both methods.

| Path | Methods | Access and behavior |
| --- | --- | --- |
| `/` | GET | `web.xml` welcome file dispatches to `/posts`. |
| `/posts` | GET | Public list of visible, live stories. |
| `/post` | GET | Public visible, live story by `slug` query parameter. |
| `/posts`, `/post` | POST | Requires any signed-in account and valid CSRF token; `like`, `comment`, and `subscribe` actions. The bundled forms post to `/posts`. |
| `/login` | GET, POST | Public sign-in. |
| `/register` | GET, POST | Public registration. |
| `/logout` | POST | Requires a valid CSRF token; invalidates the session. GET returns method not allowed. |
| `/editor` | GET, POST | `editor` or `admin`; story create/edit and editor dashboard. |
| `/admin`, `/admin/*` | GET, POST | `admin` only. The view uses `/admin?tab=overview`, `posts`, `comments`, `users`, `logins`, `messages`, or `categories`; these are query tabs, not separate servlets. |
| `/following` | GET | `user` only. Displays followed active editors and their visible live story count. |
| `/notifications` | GET, POST | Any signed-in role. GET lists the current user's inbox; POST marks that user's notifications read. |
| `/contact` | GET, POST | Public contact form; POST requires a valid CSRF token. |
| `/about` | GET | Public information page. |

Mappings come from the `@WebServlet` annotations in the controller classes; the route table describes implemented mappings, not a separate API contract. See [`web.xml`](https://github.com/Ingeri/java-blog/blob/main/src/main/webapp/WEB-INF/web.xml) for the welcome-file configuration.
