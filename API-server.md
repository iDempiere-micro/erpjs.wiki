The main backend serving the [GraphQL](https://graphql.org/) requests from the client 
and running jobs like invoicing, downloading currency rates etc. Stored in `apps/api`.

The default implementation uses [PostgreSQL](https://www.postgresql.org/), but 
any [TypeORM](https://typeorm.io/#/) supported relation database should work (MySQL, MariaDB, CockroachDB, 
Microsoft SQL Server, Oracle). 

The server is tested on [Dokku](https://dokku.com/). 