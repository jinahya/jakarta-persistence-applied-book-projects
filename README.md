# jakarta-persistence-applied-book-projects

The projects of *Jakarta Persistence Applied*, each a git submodule, at the commits the book is written against.
The Jakarta Data and Spring Data projects, `*-jakarta-data` and `*-spring-data`, and the Docker images of the sample
databases, `*-docker`, are not here: the `-data` projects, with their parent POM, are in
[`jakarta-persistence-applied-book-projects-data`](https://github.com/jinahya/jakarta-persistence-applied-book-projects-data),
and the images are repositories of their own.

| Project | What |
|---|---|
| [`db2-sample-database-persistence`](https://github.com/jinahya/db2-sample-database-persistence) | Jakarta Persistence mappings of the IBM Db2 `SAMPLE` database |
| [`heads-of-governments-persistence`](https://github.com/jinahya/heads-of-governments-persistence) | Jakarta Persistence mappings of a small SQLite database of heads of government |
| [`imdb-non-commercial-datasets-persistence`](https://github.com/jinahya/imdb-non-commercial-datasets-persistence) | Jakarta Persistence mappings of a sample of the IMDb non-commercial datasets in SQLite, which each reader builds (the data is not shipped) |
| [`mysql-sakila-persistence`](https://github.com/jinahya/mysql-sakila-persistence) | Jakarta Persistence mappings of the MySQL Sakila sample database |
| [`oracle-sample-schemas-persistence`](https://github.com/jinahya/oracle-sample-schemas-persistence) | Jakarta Persistence mappings of the Oracle Database sample schemas (CO, HR, SH) |
| [`postgresql-demodb-persistence`](https://github.com/jinahya/postgresql-demodb-persistence) | Jakarta Persistence mappings of the PostgreSQL demo database |
| [`sqlserver-samples-persistence`](https://github.com/jinahya/sqlserver-samples-persistence) | Jakarta Persistence mappings of the Microsoft SQL Server sample databases |

## The parent POM

`pom.xml`, at the top of this repository, is `io.github.jinahya:jakarta-persistence-applied-book-projects`, the parent of
every `*-persistence` project here.
It holds what every project shares, and nothing a single one of them needs alone.

- **Properties:** the compiler releases (21 for main, 25 for test), the `persistence.*` properties the test
  `persistence.xml` files read, the metamodel generator, the surefire and failsafe versions.
- **`dependencyManagement`:** the bills of materials (`jakarta.jakartaee-bom`, `jinahyaee-bom-11`, `junit-bom`,
  `mockito-bom`, `slf4j-bom`, `jackson-bom`), the Jakarta EE 11 providers and implementations (not the JAXB runtime,
  which is Hibernate ORM's), the JDBC drivers, and the test libraries.
- **`pluginManagement`:** the plugin versions, with the JaCoCo executions and the failsafe configuration every project
  uses. The failsafe executions stay in each project's `failsafe` profile, so that no integration test runs without it.
- **`build/plugins`:** the enforcer rules: dependency convergence, Java 25, Maven 3.6.3, and existing profile ids.

A project keeps in its own POM what is its own: its provider and generation profiles, its `failsafe` profile, the
libraries only it uses (jOOQ, geolatte, bit-io, ...), and the configuration of the plugins it runs.

A project finds the parent at its default `relativePath`, `../pom.xml`, so a clone with its submodules builds a
project without installing the parent first.
A project cloned alone takes the parent from the local repository; install it from a clone of this repository:

```shell
$ ./mvnw install
```

The profile `all` builds the parent and the six `*-persistence` projects in one reactor:

```shell
$ ./mvnw -Pall install
```

The parent was a repository of its own,
[`jakarta-persistence-applied-parent`](https://github.com/jinahya/jakarta-persistence-applied-parent), until `38a83b9`.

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

The parent POM is this repository's own `pom.xml`, which a project finds without installing it (see
[The parent POM](#the-parent-pom)). A project may depend on a `-SNAPSHOT` of `jinahya-persistence` (see
[Inter-dependencies](#inter-dependencies)), which is not on Maven Central; install it first from its own repository:

```shell
$ cd jinahya-persistence
$ ./mvnw install -DskipTests
```

## Inter-dependencies

Some projects use `jinahya-persistence` as an `io.github.jinahya` artifact; none uses another project here. Between
releases, a project's `develop` may use its `-SNAPSHOT`, which has to be installed first (see [Building](#building)); a
release uses released versions only.

| Project | Depends on | Artifact | Scope |
|---|---|---|---|
| `db2-sample-database-persistence` | `jinahya-persistence` | `jinahya-persistence-more` | `compile` |
| | | `jinahya-persistence-test-utils` | `test` |
| | | `jinahya-persistence-utils` | `test` |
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

`heads-of-governments-persistence` does not use `jinahya-persistence`.

[`jinahya-persistence`](https://github.com/jinahya/jinahya-persistence), the library in the table, is not here: it is
managed with its sibling `jinahyaee-bom`. A project on one of its `-SNAPSHOT`s needs it installed from that repository.

`jinahya-persistence-test-utils` depends on `jinahya-persistence-utils` at `compile` scope, so a project that
declares the former gets the latter too: `mysql-sakila-persistence`'s tests use both, and declare only
`jinahya-persistence-test-utils`.

