## Rationale

This document exists to enable implementation of a `fingerprint` method for a given parsetree that is compatible across different libraries (in different languages) that build upon libpg_query. Initially this is aimed to synchronize fingerprinting of `pg_query` (Ruby) and `pg_query.go` (Go).

The goal of fingerprinting is to allow you to identify similar queries that are different only because of the specific object that is being queried for (i.e. different user ids/etc), or because of formatting.

It is inspired by what Postgres' `pg_stat_statements` extension does in order to generate a `queryid` that is used to group similar queries together for statistics purposes.

Different from `pg_stat_statements`, we generate the fingerprint based on the raw parsetree, instead of the post-analysis parsetree. This means that we treat a query that is run on master and slave as the same, even if the relation OIDs are different (`pg_stat_statements` would see different relation oids as different queries).

## Version 0 (Ruby only, deprecated)

This is what `pg_query` (Ruby) used to do for fingerprinting. Its not portable and not advised for future usage.

## Version 1

* In general, all relevant tokens are collected into an array, and then a hash of all is computed using SHA-1
* Nodes in the AST are traversed top-down
* All nodes in a multi-statement AST are processed (so `SELECT 1; SELECT 2;` parsed as one statement will give you one fingerprint)
* Node type is written first, in Postgres source convention (e.g. `A_Const`)
* Then, in normal cases, going by alphabetic order of the field names, each field's value is written as a string token into the result array for hashing
  * nil values are not written
  * 0 is written as "0" (like any integer is)
  * Enums are written as their integer values
  * Node values are traversed immediately (so their tokens go first, fields that follow go afterwards)
* `List` nodes (including a simple array that contains nodes)
  * If parent field name is `targetList`, `cols` or `rexpr`:
    * Fingerprint each node, and store the resulting tokens in an array
    * Ignore duplicate nodes (based on equivalent fingerprint tokens)
    * Sort nodes by its tokens (simple string comparison)
    * Write sorted tokens into the result hash
  * Otherwise just fingerprint each node in original order
* Node types to be ignored
  * `A_Const`
  * `Alias`
  * `Paramref`
* Attributes to be ignored
  * `location` (for all nodes)
  * `ResTarget.name` (if parent field name is `targetList`)
  * `DeallocateStmt.name`