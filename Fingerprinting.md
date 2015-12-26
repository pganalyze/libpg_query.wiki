## Rationale

This document exists to enable implementation of a `fingerprint` method for a given parsetree that is compatible across different libraries (in different languages) that build upon libpg_query. Initially this is aimed to synchronize fingerprinting of `pg_query` (Ruby) and `pg_query.go` (Go).

The goal of fingerprinting is to allow you to identify similar queries that are different only because of the specific object that is being queried for (i.e. different user ids/etc), or because of formatting.

It is inspired by what Postgres' `pg_stat_statements` extension does in order to generate a `queryid` that is used to group similar queries together for statistics purposes.

Different from `pg_stat_statements`, we generate the fingerprint based on the raw parsetree, instead of the post-analysis parsetree. This means that we treat a query that is run on master and slave as the same, even if the relation OIDs are different (`pg_stat_statements` would see different relation oids as different queries).

## Mechanism (Version 0, deprecated)

This is what `pg_query` (Ruby) used to do for fingerprinting. Its not portable and not advised for future usage.

## Mechanism (Version 1)

...