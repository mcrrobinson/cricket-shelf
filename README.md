# cricket-shelf

An online bookshop for cricket books, written as coursework for an Enterprise Web Architectures module at the University of Portsmouth (spring 2023). It is a Java EE 8 web application: registered customers can search for books, add them to a basket, check out with a saved card and address, and follow their orders; administrators can see every order and move it through its statuses.

It was built to meet a set brief, so it is a demonstration system rather than a real shop: no payment is taken and the book catalogue is a handful of sample titles.

## Features

- Sign up, log in and log out, with a server-side session. The book, search, basket, checkout and orders pages and the JSON API redirect to the login page when not signed in.
- Home page with recently added and recently viewed books.
- Search, book detail pages and related books.
- Basket, and checkout with stored delivery addresses and payment cards (new ones can be added during checkout).
- Order history. A customer can cancel their own order; an administrator can list all orders and change an order's status.

## How it is built

```mermaid
flowchart LR
    browser[Browser<br>JSP pages + fetch calls] --> web[WebServlet<br>page routes]
    browser --> auth[AuthServlet<br>login, signup]
    browser --> api[ControllerServlet<br>/api/* JSON]
    web --> ejb[Session facades<br>EJB]
    auth --> ejb
    api --> ejb
    ejb --> jpa[JPA entities<br>EclipseLink]
    jpa --> db[(Java DB / Derby<br>cricketstore)]
```

| Layer | Where | Notes |
| --- | --- | --- |
| Views | `src/main/webapp/index.jsp`, `WEB-INF/view/*.jsp`, `WEB-INF/jspf/` | Home, search, book, basket, checkout, orders, login and signup pages with a shared header and footer |
| Page routes | `controller/WebServlet.java` | `/book`, `/search`, `/basket`, `/checkout`, `/orders` |
| Authentication | `controller/AuthServlet.java` | `/login`, `/signup`, `/api/login`, `/api/signup` |
| JSON API | `controller/ControllerServlet.java` | `/api/cart/*`, `/api/order/*`, `/api/orders/*`, `/api/search`, `/api/addresses`, `/api/cards`, `/api/recently-viewed`, `/api/recently-added`, `/api/related-books`, `/api/logout` |
| Business logic | `session/*Facade.java` | One stateless facade per entity, on a common `AbstractFacade` |
| Persistence | `entity/*.java`, `META-INF/persistence.xml` | JPA entities for users, books, authors, genres, baskets, orders, cards and addresses, using the JNDI data source `jdbc/cricketbooksbean` |
| Schema | `src/main/webapp/internal/db/setup.sql` | Creates the eleven tables |

The full URL mapping is in `src/main/webapp/WEB-INF/web.xml`.

## Documentation in the repository

- [Requirements document](Requirements_Document.pdf)
- [Project report](src/main/webapp/internal/report/report.pdf) (design diagrams, implementation notes and testing)
- Design diagrams as draw.io files in `src/main/webapp/internal/`: system context, container and API component diagrams, and the entity relationship diagram (`erd.drawio`)
- Generated Javadoc in `src/main/webapp/internal/javadoc/`

## Requirements

- JDK 8
- Maven (the project is a `war` build) or NetBeans, which the setup steps below assume
- GlassFish Server Open Source Edition 4.1.1
- Java DB (Apache Derby) running on port 1527

## Build and run

Complete the [setup](#setup) below once, then either run the project from NetBeans or build the archive yourself and deploy it to GlassFish:

```sh
mvn package
```

The servlets redirect to paths under `/cricket-shelf`, so the application must be deployed with the context root `cricket-shelf`; it is then served at `http://localhost:8080/cricket-shelf/`.

The schema script creates empty tables (its sample `insert` statements are commented out). `src/test/java/populate/PopulateTable.java` inserts five sample books, but it expects thumbnail images that are not in the repository, so books need adding by hand or with an adapted version of that script. To make a user an administrator, set the `admin` column on their row in `USERS`.

## Setup

These steps use the NetBeans Services tab and the GlassFish admin console.

### Create local glassfish server
1. Services
2. Servers 
3. Add Server
4. GlassFish Server Open Source Edition 4.1.1 
5. Next
6. Browse > C:\glassfish4\glassfish\domains\domain1
7. Next 
8. Finish
9. Start server

### Create local database
1. Services
2. Databases
3. Java DB
4. Create Database
5. Copy paste the following

| Property | Value |
| --- | --- |
Database Name | cricketstore
User Name | root
Password | password
6. OK
7. Create the database by executing the code in `src/main/webapp/internal/db/setup.sql`

### Create JDBC Connection Pool
1. Navigate to http://localhost:4848 
2. Resources 
3. JDBC 
4. JDBC Connection Pools 
5. New... 
6. Pool Name: cricketstore 
7. Resource Type: javax.sql.DataSource 
8. Database Driver Vendor: Derby 
9. Next > Scroll to additional properties

Copy and paste the following properties:
| Property | Value |
| --- | --- |
URL | jdbc:derby://localhost:1527/cricketstore
User | root
Password | password
ServerName | localhost
PortNumber | 1527
DatabaseName | cricketstore

10. Finish
11. Ping to check...

### Create JDBC Resource
1. Click on JDBC Resources
2. New...
3. JNDI Name: jdbc/cricketbooksbean
4. Pool Name: cricketstore
5. OK

## Status and limitations

- University coursework, submitted in May 2023 and not maintained. It has not been rebuilt or redeployed since, so treat the build as untested on current tools.
- Passwords are stored and compared as plain text, and card numbers are stored unencrypted. Do not put real details into it.
- The database user and password in the setup steps are local development defaults and are also written into `glassfish-resources.xml`.
- There are no automated tests; `src/test/` only holds the table population helper.
- `src/main/webapp/start.html` links to some documents under names that do not match the files in `internal/`.
