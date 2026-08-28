# keycloak-liquibase-fork

Proof of concept for option 1 of [keycloak#43391](https://github.com/keycloak/keycloak/issues/43391).

This module is derived from Liquibase 4.33.0, the last stream published under the Apache License 2.0.
The previous commit is a verbatim import of `liquibase-standard/src/main` at
`cdba02387aee062ea7f46bf1de0f458f794b06c2`, so everything this fork changes can be read as a diff
against upstream. Liquibase is a trademark of Liquibase Inc. and the name is used here only to describe
where this code came from. All original copyright and license notices are retained, and `LICENSE.txt` is
the Apache License 2.0 as shipped by that release.

Keycloak already resolves Liquibase 4.33.0 through the Quarkus BOM, so this is a drop-in replacement:
no Keycloak source file changes, and no imports move.

## What was changed

* `liquibase/osgi` removed, along with `liquibase/util/OsgiUtil.java`. Keycloak runs on Quarkus.
* `Scope.java`, `CustomChangeWrapper.java` and `LiquibaseUtil.java` edited to drop the OSGi call sites.
  `CustomChangeWrapper` now uses `Class.forName` where it used `OsgiUtil.loadClass`.
* `FormattedSqlChangeLogSerializer` removed. It is the only class pulling in Ant, and Keycloak does not
  serialize changelogs.
* `ZipResourceAccessor` takes an explicit `(ClassLoader) null` cast, because `FileSystems.newFileSystem`
  is ambiguous when compiled at release 17.
* `liquibase/util/grammar` vendored from the javacc output, and the 13 `META-INF/services` files that
  upstream generates at build time materialized as static files. Both so the module builds with the
  stock Keycloak toolchain, with no extra plugins.
* Classes not reachable from Keycloak's use dropped, and the service registrations pruned to match:
  984 of the 1072 files are kept, 88,703 lines.

## Why it is not smaller

Cutting to only what Keycloak exercises saves about 8%, because the `META-INF/services` registrations
pull most of the module back in. Two specific attempts:

* **snapshot cannot go.** The `indexExists`, `columnExists`, `tableExists` and `uniqueConstraintExists`
  preconditions in the jpa changelogs are built on `SnapshotGeneratorFactory`, and so is `isApplicable()`
  in every custom change.
* **diff can partly go**, worth 6.7%, but it breaks compilation in 17 core files because `Database`
  declares methods taking `DiffToChangeLog` and `GlobalConfiguration` references `DiffCommandStep`.

Every further edit is one more conflict each time this is rebased onto a Liquibase release as it
converts to Apache 2.0 under the FSL two year grant. Trimming can be done incrementally later if it ever
becomes worth it; code that is never touched costs nothing to carry.

## Validating

Both modules that touch the Liquibase SPI compile against this fork with no source changes:

    mvn -pl liquibase-fork,model/jpa clean install -DskipTests

That covers the 35 custom change classes and the 12 extension points under
`model/jpa/src/main/java/org/keycloak/connections/jpa/updater/liquibase`, including
`KeycloakLiquibase extends Liquibase`, `CustomLockService extends StandardLockService`,
`UpdatedMySqlDatabase extends MySQLDatabase` and `MySQL8VarcharType extends VarcharType`.
`quarkus/runtime` compiles too, which is where `DatabaseIndexChecker` walks the parsed changelog.

The changelogs under `model/jpa/src/main/resources/META-INF` were run end to end, 221 changesets, against
PostgreSQL 16, MySQL 8.4, MariaDB 11 and SQL Server, and the resulting schema was compared with the schema
produced by stock Liquibase 4.33.0. `pg_dump --schema-only` and `mysqldump --no-data` are identical apart
from the random tokens `pg_dump` emits per run.

What has not been done yet: running a full Keycloak distribution against a live database. The migration
above was driven through the Liquibase API directly, with the custom changes stubbed out, because they
need a `KeycloakSession` bound to the thread. That is the next step.

Note for MySQL and MariaDB: the server needs `--character-set-server=utf8mb3`, otherwise changeset 1.9.1
fails with "Row size too large" on the `REALM.CERTIFICATE` alter. This is not related to the fork, stock
Liquibase behaves the same way.
