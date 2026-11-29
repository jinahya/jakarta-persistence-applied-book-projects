# jakarta-persistence-applied-book-projects

The projects of *Jakarta Persistence Applied*, each a git submodule, at the commits the book is written against.
The Jakarta Data and Spring Data projects, `*-jakarta-data` and `*-spring-data`, and their parent POM,
`jakarta-persistence-applied-data-parent`, are under `_data/`; the Docker images of the sample databases, `*-docker`,
are under `_docker/`; the others are at the top.

| Project | What |
|---|---|
| [`db2-sample-database-jakarta-data`](https://github.com/jinahya/db2-sample-database-jakarta-data) | Jakarta Data, on the IBM Db2 `SAMPLE` database (scaffold) |
| [`db2-sample-database-persistence`](https://github.com/jinahya/db2-sample-database-persistence) | Jakarta Persistence mappings of the IBM Db2 `SAMPLE` database |
| [`db2-sample-database-spring-data`](https://github.com/jinahya/db2-sample-database-spring-data) | Spring Data, on the IBM Db2 `SAMPLE` database (scaffold) |
| [`heads-of-governments-jakarta-data`](https://github.com/jinahya/heads-of-governments-jakarta-data) | Jakarta Data, on the heads-of-governments database |
| [`heads-of-governments-persistence`](https://github.com/jinahya/heads-of-governments-persistence) | Jakarta Persistence mappings of a small SQLite database of heads of government |
| [`heads-of-governments-spring-data`](https://github.com/jinahya/heads-of-governments-spring-data) | Spring Data, on the heads-of-governments database |
| [`jakarta-persistence-applied-parent`](https://github.com/jinahya/jakarta-persistence-applied-parent) | The parent POM of the `*-persistence` projects: the versions and plugins they share |
| [`jakarta-persistence-applied-data-parent`](https://github.com/jinahya/jakarta-persistence-applied-data-parent) | The parent POM of the `*-jakarta-data` and `*-spring-data` projects: the versions and plugins they share, no platform |
| [`mysql-sakila-jakarta-data`](https://github.com/jinahya/mysql-sakila-jakarta-data) | Jakarta Data, on the Sakila sample database |
| [`mysql-sakila-persistence`](https://github.com/jinahya/mysql-sakila-persistence) | Jakarta Persistence mappings of the MySQL Sakila sample database |
| [`mysql-sakila-spring-data`](https://github.com/jinahya/mysql-sakila-spring-data) | Spring Data, on the Sakila sample database |
| [`oracle-sample-schemas-jakarta-data`](https://github.com/jinahya/oracle-sample-schemas-jakarta-data) | Jakarta Data, on the Oracle Database sample schemas |
| [`oracle-sample-schemas-persistence`](https://github.com/jinahya/oracle-sample-schemas-persistence) | Jakarta Persistence mappings of the Oracle Database sample schemas (CO, HR, SH) |
| [`oracle-sample-schemas-spring-data`](https://github.com/jinahya/oracle-sample-schemas-spring-data) | Spring Data, on the Oracle Database sample schemas |
| [`postgresql-demodb-jakarta-data`](https://github.com/jinahya/postgresql-demodb-jakarta-data) | Jakarta Data, on the PostgreSQL demo database |
| [`postgresql-demodb-persistence`](https://github.com/jinahya/postgresql-demodb-persistence) | Jakarta Persistence mappings of the PostgreSQL demo database |
| [`postgresql-demodb-spring-data`](https://github.com/jinahya/postgresql-demodb-spring-data) | Spring Data, on the PostgreSQL demo database |
| [`postgresql-demodb-docker`](https://github.com/jinahya/postgresql-demodb-docker) | Docker images of PostgreSQL with the demo database loaded on first start |
| [`sqlserver-samples-jakarta-data`](https://github.com/jinahya/sqlserver-samples-jakarta-data) | Jakarta Data, on the SQL Server sample databases |
| [`sqlserver-samples-persistence`](https://github.com/jinahya/sqlserver-samples-persistence) | Jakarta Persistence mappings of the Microsoft SQL Server sample databases |
| [`sqlserver-samples-spring-data`](https://github.com/jinahya/sqlserver-samples-spring-data) | Spring Data, on the SQL Server sample databases |
| [`sql-server-samples-docker`](https://github.com/jinahya/sql-server-samples-docker) | Docker images of SQL Server, one per version and sample database, with the database loaded on first start |

## Companion chapters

The chapters the printed book leaves out, Oracle HR and SH and SQL Server WideWorldImporters and FutonManufacturing,
are in [`companion-chapters/`](companion-chapters/), one PDF each.

## Cloning

```shell
$ git clone --recurse-submodules https://github.com/jinahya/jakarta-persistence-applied-book-projects.git
```

A version of the book is a tag of this repository; to get the projects as that version shows them:

```shell
$ git clone --branch <version> --recurse-submodules https://github.com/jinahya/jakarta-persistence-applied-book-projects.git
```

## Updating

```shell
$ git pull --recurse-submodules                  # to the commits this repository points at
$ git submodule update --remote --merge          # or, to the tip of each project's develop
```

The first keeps the projects as the book shows them; the second goes past it.

## Building

Each project builds on its own, with its own wrapper, from its own directory; see its `README.md`. They need Java 25.

A project may depend on a `-SNAPSHOT` of another project here (see [Inter-dependencies](#inter-dependencies)), which
is not on Maven Central. Install that project first, `heads-of-governments-persistence` say:

```shell
$ cd heads-of-governments-persistence
$ ./mvnw install -DskipTests
```

## Inter-dependencies

Some projects use another one here, or `jinahya-persistence`, as an `io.github.jinahya` artifact. Between releases, a project's `develop` may
use the other's `-SNAPSHOT`, which has to be installed first (see [Building](#building)); a release uses released
versions only.

| Project | Depends on | Artifact | Scope |
|---|---|---|---|
| `heads-of-governments-jakarta-data` | `heads-of-governments-persistence` | `heads-of-governments-persistence` | `compile` |
| `heads-of-governments-spring-data` | `heads-of-governments-persistence` | `heads-of-governments-persistence` | `compile` |
| `mysql-sakila-persistence` | `jinahya-persistence` | `jinahya-persistence-test-utils` | `test` |
| `oracle-sample-schemas-persistence` | `jinahya-persistence` | `jinahya-persistence-more` | `compile` |
| | | `jinahya-persistence-utils` | `compile` |
| | | `jinahya-persistence-test-utils` | `test` |
| | | `jinahya-persistence-more-test` | `test` |
| `postgresql-demodb-persistence` | `jinahya-persistence` | `jinahya-persistence-more` | `compile` |
| | | `jinahya-persistence-utils` | `compile` |
| | | `jinahya-persistence-test-utils` | `test` |
| `sqlserver-samples-persistence` | `jinahya-persistence` | `jinahya-persistence-more` | `compile` |
| | | `jinahya-persistence-test-utils` | `test` |
| | | `jinahya-persistence-more-test` | `test` |

`heads-of-governments-persistence` depends on no other project here.

[`jinahya-persistence`](https://github.com/jinahya/jinahya-persistence), the library in the table, is not here: it is
managed with its sibling `jinahyaee-bom`. A project on one of its `-SNAPSHOT`s needs it installed from that repository.

`jinahya-persistence-test-utils` depends on `jinahya-persistence-utils` at `compile` scope, so a project that
declares the former gets the latter too: `mysql-sakila-persistence`'s tests use both, and declare only
`jinahya-persistence-test-utils`.

