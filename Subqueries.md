Tests to check support for table subqueries (IN and EXISTS) and common table expressions (WITH) in the 
different platforms.

SELECT from WITH
```sql
    WITH sample AS
        (
        SELECT
            id
        FROM
            alpha_source
        WHERE
            ID < 10
        )

    SELECT
        id
    FROM
        sample
    WHERE
        ID < 8
```
IN (SELECT from WITH)
```sql
    WITH sample AS
        (
        SELECT
            id
        FROM
            alpha_source
        WHERE
            ID < 10
        )

    SELECT
        id
    FROM 
        alpha_source
    WHERE
        alpha_source.id IN 
            (
            SELECT
                id
            FROM
                sample
            WHERE
                ID < 5
            )
```
FROM (SELECT from WITH)
```sql
    WITH sample AS
        (
        SELECT
            id
        FROM
            alpha_source
        WHERE
            ID < 10
        )

    SELECT
        alpha_source.id
    FROM
        alpha_source,
        (
        SELECT
            id
        FROM
            sample
        WHERE
            ID < 5
        ) AS subsample
    WHERE
        alpha_source.id = subsample.id
```




# PostgreSQL
### Version
* PostgreSQL 9.4.7 - PASS

# MySQL/MariaDB
### Versions
* MySQL 5.6.29
* MariaDB 10.0.23


# Apache Derby
### Version
* Derby 10.12.1.1


# HyperSQL
### Version
* HSQLDB 2.3.3

# SQLServer
### Version
* SQLServer 2012 (SP1)


# Oracle
### Version

