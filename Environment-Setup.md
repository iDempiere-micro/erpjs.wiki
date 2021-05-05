This page explains what you need to set up the environment to run EolERP.

- Node.JS 12+ for running the API server; switch with commands like `nvm use v10.18.1`
- Keyclock (you can import the sample realm by using `real-export.json` from the `docs` folder).
- PostgreSQL is the default database engine

# Node.JS
To run the API server, you need to have Node.JS installed. Download a supported version from [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and install it. You should probably use the latest LTS version.

# Keyclock
We use [Keycloak](https://www.keycloak.org/) for authentication. If you need to just test Keycloak, then please look at [Keycloak on Docker](https://www.keycloak.org/getting-started/getting-started-docker) and you can be up and running in no time.
If you later need to run Keycloak on Dokku, please have a look at [keycloak-dokku](https://github.com/davidpodhola/keycloak-dokku).
You can also find the other options at [https://www.keycloak.org/getting-started](https://www.keycloak.org/getting-started).

# PostgreSQL
[PostgreSQL](https://www.postgresql.org/) is used as the default database engine and we test EolERP on it. However, since [TypeORM](https://typeorm.io/) is used to generate the SQL commands, with little effort any other TypeORM-supported relational database could be used like MySQL, MariaDB, CockroachDB, SQLite, Microsoft SQL Server, Oracle or SAP Hana.
