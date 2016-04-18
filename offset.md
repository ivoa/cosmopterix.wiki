# OFFSET
Tests to verify that we can implement OFFSET on each of the platforms.
## PostgreSQL

## MySQL/MariaDB
### Summary

* `[ORDER BY <sort_column>]` is separate
* `[LIMIT <row_count>]` is separate
* `[OFFSET <row_offset>]` requires `[LIMIT <row_count>]`

### Definition

    [ORDER BY <sort_column>]
    [LIMIT <row_count> [OFFSET <row_offset>]]

Both MySQL and MariaDB support OFFSET, as part of the LIMIT clause. If we don't have a TOP limit in the ADQL query we can introduce an artificial LIMIT using a suitable large number, the vakue of MAXROWS + 1 from the TAP service is a good candidate or the maximum value for a signed integer, 4294967295.

### Examples

    SELECT id, ra, decl FROM alpha_source ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10,10 ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source LIMIT 4294967295 OFFSET 10 ;

    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10,10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 4294967295 OFFSET 10 ;


## HSQLDB

## Derby

## SQLServer

## Oracle

## Sybase
