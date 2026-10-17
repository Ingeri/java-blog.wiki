# Architecture and Request Flow

## Components

- **Servlets** map incoming paths, check the session and role where needed, run JDBC operations, and forward requests to JSP views.
- **JSPs** are under `src/main/webapp/WEB-INF/views/`, so they are reached through servlet forwards rather than direct browser requests.
- **MySQL** stores application data. `DBConnection` opens JDBC connections using MySQL Connector/J; there is no ORM or connection pool in the repository.
- **Maven** builds a WAR named `java-blog.war`. The Servlet API is a provided dependency, so the deployed container supplies it.

The core wiring is in [`web.xml`](https://github.com/Ingeri/java-blog/blob/main/src/main/webapp/WEB-INF/web.xml), servlet annotations in [`src/main/java/com/blog/controller`](https://github.com/Ingeri/java-blog/tree/main/src/main/java/com/blog/controller), and [`DBConnection.java`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/util/DBConnection.java).

```mermaid
flowchart LR
    Browser --> Tomcat
    Tomcat --> Servlet[Jakarta Servlet]
    Servlet --> Security[AppSecurity session and CSRF checks]
    Servlet --> JDBC[DBConnection and JDBC]
    JDBC --> MySQL[(MySQL)]
    Servlet --> JSP[WEB-INF JSP view]
    JSP --> Browser
```

## Request flow

1. Tomcat dispatches a URL to the servlet whose `@WebServlet` mapping matches it. The welcome file in `web.xml` is `posts`.
2. A servlet reads request parameters and, for protected operations, checks the session's `userId` and `role` with [`AppSecurity`](https://github.com/Ingeri/java-blog/blob/main/src/main/java/com/blog/util/AppSecurity.java).
3. Mutating POST requests validate the session-bound `csrf` token. Database work uses prepared statements through JDBC.
4. The servlet forwards display requests to a JSP under `WEB-INF/views`; action requests generally redirect back to a page.

`AuthServlet` handles `/login`, `/register`, and `/logout`; `PostServlet` handles `/posts` and `/post`. The editor, admin, following, notifications, contact, and about mappings are in their correspondingly named controller classes. See [Authentication, roles, and permissions](Authentication-and-Permissions.md) for the methods and access boundaries of each mapping.

## Deployment boundary

The project uses Jakarta EE Web API 10.0.0 and the Jakarta Servlet 6 web descriptor, and the README calls for Tomcat 10.1 or newer. A pre-Jakarta `javax.servlet` container such as Tomcat 9 does not match this application.
