Tests to check how OFFSET and LIMIT are implemented on each of the platforms, and to verify that it will be possible to implement the syntax proposed in ADQL 2.1.

# ADQL
### Version
* ADQL 2.1

### Definition
    [TOP <row_limit>]
    [ORDER BY <sort_column>]
    [OFFSET <row_offset>]

### Summary
* `TOP` is separate
* `ORDER BY` is separate
* `OFFSET` is separate

The current proposal is to add `OFFSET` to ADQL as a separate element, but not to link it with the `TOP` or `ORDER BY` clauses.

The current proposal is to use the existing `TOP` element to limit the number of rows, and use a combination of `TOP` and `OFFSET` to provide pagination.

# SQL
### Version
* SQL 2011

### Definition
    [ORDER BY <sort specification list>]
    [OFFSET <offset row count> {ROW | ROWS}]
    [FETCH FIRST <fetch first quantity> {ROW | ROWS} ]

### Summary

Text from SQL-2011 (draft) specification (Part 2: Foundation (SQL/Foundation))

> A &lt;query expression> can contain an optional &lt;order by clause>.
> The ordering of the rows of the table specified by the &lt;query expression>
> is guaranteed only for the &lt;query expression> that immediately contains
> the &lt;order by clause>.
> 
> A &lt;query expression> can also optionally contain a &lt;result offset clause>,
> which may limit the cardinality of the derived table by removing a
> specified number of rows from the beginning of the derived table.
> 
> If a &lt;query expression> contains both an &lt;order by clause> and a
> &lt;result offset clause>, then the rows in the derived table are first sorted
> according to the &lt;order by clause> and then limited by dropping the number
> of rows specified in the &lt;result offset clause> from the beginning of the
> result produced by the &lt;query expression>.
> 
> If the cardinality of the result of an evaluation of a &lt;query expression>
> is less than the offset value specified by a &lt;result offset clause>,
> then the derived table is empty.
> 
> A &lt;query expression> can also optionally contain a &lt;fetch first clause>,
> which may limit the cardinality of the derived table.
> 
> If a &lt;query expression> contains both an &lt;order by clause> and a
> &lt;fetch first clause>, then the rows in the derived table are first sorted
> according to the &lt;order by clause> and then limited to the number of
> rows specified in the &lt;fetch first clause>.
> 
> The &lt;fetch first clause> may specify this limit either as an exact number
> of rows, or as a percentage.
> 
> In addition, if WITH TIES is specified, then any peers of retained rows
> are also retained in the result. A &lt;query expression> may contain both
> a &lt;result offset clause> and a &lt;fetch first clause>, in which case the
> &lt;result offset clause> is applied first, followed by the &lt;fetch first clause>.
> 
> If the cardinality of the result of an evaluation of a &lt;query expression>
> is less than the limit specified by a &lt;fetch first clause>, then the
> &lt;fetch first clause> has no effect on the derived table.



# PostgreSQL
### Version
* PostgreSQL 9.4.7

### Definition
    [ORDER BY <sort_column>]
    [LIMIT <row_count>]
    [OFFSET <row_offset>]

### Summary
* `ORDER BY` is separate
* `LIMIT` is separate
* `OFFSET` is separate

PostgreSQL accepts `ORDER BY`, `LIMIT` and `OFFSET` as separate elements.

### Examples
    SELECT id, ra, decl FROM alpha_source ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 OFFSET 10 ;

    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 OFFSET 10 ;

# MySQL/MariaDB
### Versions
* MySQL 5.6.29
* MariaDB 10.0.23

### Definition
    [ORDER BY <sort_column>]
    [LIMIT <row_count> [OFFSET <row_offset>]]

### Summary
* `ORDER BY` is separate
* `OFFSET` requires `LIMIT`

Both MySQL and MariaDB support `OFFSET`, as part of the `LIMIT` clause.

If we don't have a `TOP` limit in the ADQL query we can introduce an artificial `LIMIT` using a suitable large number, the value of `(MAXROWS + 1)` from the TAP service is a good candidate, or the maximum value for a signed integer, 4294967295.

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

# Apache Derby
### Version
* Derby 10.12.1.1

### Definition
    [ORDER BY <sort_column>]
    [OFFSET <row_offset> ROWS]
    [FETCH FIRST <row_count> ROWS ONLY]

### Summary
* `ORDER BY` is separate
* `OFFSET` is separate
* `FETCH FIRST` is separate

Derby accepts `ORDER BY`, `OFFSET` and `FETCH FIRST` as separate elements.

### Examples
    SELECT id, ra, decl FROM alpha_source ;
    SELECT id, ra, decl FROM alpha_source FETCH FIRST 10 ROWS ONLY ;
    SELECT id, ra, decl FROM alpha_source OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source OFFSET 10 ROWS FETCH FIRST 10 ROWS ONLY ;

    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC FETCH FIRST 10 ROWS ONLY ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ROWS FETCH FIRST 10 ROWS ONLY ;

# HyperSQL
### Version
* HSQLDB 2.3.3

### Definition
    [ORDER BY <sort_column>]
    [LIMIT <row_count>]
    [OFFSET <row_offset>]

### Summary
* `ORDER BY` is separate
* `LIMIT` is separate
* `OFFSET` is separate
* `LIMIT` and `OFFSET` can be in any order

HyperSQL accepts `ORDER BY`, `LIMIT` and `OFFSET` as separate elements.

### Examples
    SELECT id, ra, decl FROM alpha_source ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source LIMIT 10 OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source OFFSET 10 LIMIT 10 ;

    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC LIMIT 10 OFFSET 10 ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 LIMIT 10 ;

# SQLServer
### Version
* SQLServer 2012 (SP1)

### Definition
    [ORDER BY <sort_column> [OFFSET <row_offset> ROWS [FETCH NEXT <row_count> ROWS ONLY]]]

### Summary
* `ORDER BY` is separate
* `OFFSET` requires `ORDER BY`
* `FETCH NEXT` requires `OFFSET`

SQLserver implements `ORDER BY`, `OFFSET` and `FETCH NEXT` as parts of a single construct.

A query can have `ORDER BY` on its own, but `OFFSET` can only be used with an `ORDER BY` clause, and `FETCH NEXT` can only be used with both an `ORDER BY` and `OFFSET` clauses.

* `ORDER BY 1` is allowed

An artificial `ORDER BY` clause can be created by using a numeric literal to select the sort column by number rather than by name.  

* `OFFSET 0` is allowed

The requirement for a mandatory `OFFSET` clause can be mitigated by specifying a zero offsets.

### Examples
    SELECT @@version ;

    -- Microsoft SQL Server 2012 (SP1) - 11.0.3000.0 (X64) 
    -- Oct 19 2012 13:38:57 
    -- Copyright (c) Microsoft Corporation
    -- Enterprise Edition (64-bit) on Windows NT 6.0 <X64> (Build 6002: Service Pack 2)

    SELECT id, ra, decl FROM alpha_source ;
    SELECT TOP 10 id, ra, decl FROM alpha_source ;

    --
    -- OFFSET/FETCH (version >= 2012)
    -- http://stackoverflow.com/a/25874124
    SELECT id, ra, decl FROM alpha_source ORDER BY 1 OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source ORDER BY 1 OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source ORDER BY 1 OFFSET  0 ROWS FETCH NEXT 10 ROWS ONLY ;
    SELECT id, ra, decl FROM alpha_source ORDER BY 1 OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY ;

    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ROWS ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET  0 ROWS FETCH NEXT 10 ROWS ONLY ;
    SELECT id, ra, decl FROM alpha_source ORDER BY id DESC OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY ;

Note that the `OFFSET` and `FETCH` terms were added in SQLServer 2012.
An alternative solution using ROWNUMBER() is available version 2005 and above.
See [How to implement LIMIT with Microsoft SQL Server?](http://stackoverflow.com/a/603779) (stackoverflow.com)

    --
    -- ROW_NUMBER() (version > 2005)
    -- http://stackoverflow.com/a/603779
    SELECT
        id, ra, decl
    FROM
        (
        SELECT
            query.*,
            ROW_NUMBER() OVER (ORDER BY query.id) AS _row
        FROM
            (
            SELECT
                id, ra, decl
            FROM
                alpha_source
            ) AS query
        ) AS wrapper
    WHERE
        _row BETWEEN 10 AND 20
    ;

    --
    -- ROW_NUMBER() (version > 2005)
    SELECT
        id, ra, decl
    FROM
        (
        SELECT
            id, ra, decl,
            ROW_NUMBER() OVER (ORDER BY id) AS _row
        FROM
            alpha_source
        ) AS wrapped
    WHERE
        _row BETWEEN 10 AND 20
    ;

# Oracle
### Version
* Oracle Database 11g Express Edition Release 11.2.0.2.0

### Definition
    na

### Summary
Oracle version 11 does not provide direct support for LIMIT or OFFSET.

It is possible to implement the equivalent functionality using the system generated ROWNUM column.
See [Pagination using ROWNUM] (http://www.oracle.com/technetwork/issue-archive/2006/06-sep/o56asktom-086197.html) (oracle.com)

### Examples
    SELECT id, ra, decl FROM alpha_source ;

    SELECT
        id, ra, decl
    FROM
        (
        SELECT id, ra, decl FROM alpha_source
        )
    WHERE ROWNUM <= 10
    ;

    SELECT
        id, ra, decl
    FROM
        (
        SELECT
            id, ra, decl, ROWNUM as rn
        FROM
            (
            SELECT id, ra, decl FROM alpha_source
            )
        WHERE
            ROWNUM <= 20
        )
    WHERE rn > 10
    ;

    SELECT
        id, ra, decl
    FROM
        (
        SELECT
            id, ra, decl, ROWNUM as rn
        FROM
            alpha_source
        WHERE
            ROWNUM <= 20
        )
    WHERE rn > 10
    ;

    SELECT
        id, ra, decl
    FROM
        (
        SELECT
            id, ra, decl, ROWNUM as rn
        FROM
            alpha_source
        )
    WHERE rn > 10 AND rn <= 20
    ;

# TBD
* Sybase
* DB2
* SQLite
* FireBird
