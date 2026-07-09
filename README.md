# mobilitydb-tpose-duckdb-bridge-dynlink

Phase A dynlink-mode duckdb bridge for `mobilitydb_tpose` (target `mobilitydb_tpose`).

The bridge imports only `compose:dynlink/linker` and dispatches SQL
scalar arms as CBOR envelopes through the resident provider
`mobilitydb_tpose-composed`. Aggregate / cast / table / pragma / column paths
return `duckerror::unsupported` at Phase A scope.
