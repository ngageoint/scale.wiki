Scale captures and tracks a considerable volume of job and system metadata as a part of processing. This data ultimately resides in PostgreSQL and is updated via the [Message Handler](https://github.com/ngageoint/scale/wiki/Messaging-System) and Scheduler components. Using PostgreSQL along with PostGIS allows us to support spatial data storage and complex JSON blob querying within our relational data store.

Our deployment includes a default deployment of Postgres using a community Docker image for demonstration purpose. This Postgres instance does not have any storage persistence or failover support making it unsuitable for any long-term use. For production use, we recommend use of a managed Postgres offering such as Amazon RDS or Azure Database. Configuration of a Postgres database can be a very involved process with considerable room for optimization as the size of your database grows.

We are going to focus on the configuration of Scale to connect to various backends. There is one configuration setting used by the Scale deployment to configure the various system components: environment variable `DATABASE_URL`. This environment variable follows the syntax outlined at [dj-database-url](https://github.com/kennethreitz/dj-database-url#url-schema) project. In short, it follows the form:

```
postgres://user:password@host[:port]/name
```

_Note:_ It is critical to be aware that the user must have full access to a `scale` and `silo` schema within the defined database `name` where all respective tables will be created. PostGIS extension is also required in the database.

## Marathon hosted Postgres

While Scale will deploy a local Postgres cluster automatically during launch if `DATABASE_URL` is unset, this should never be relied on for anything beyond demonstration purposes. The default Postgres deployment has no mounted persistent storage, so all Scale configuration and data will be lost if there is a container restart.

The following sample marathon.json would be a reasonable starting point to provide:

```
```

While the default deployment of Postgres made by Scale isn't production worthy, some minor additions can be made to the marathon configuration for it to be satisfactory for a short-term solution. The simplest approach would be 