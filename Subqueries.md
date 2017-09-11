Tests to check support for table subqueries (IN and EXISTS) and common table expressions (WITH) in the different platforms.

# PostgreSQL
### Version
* PostgreSQL 9.4.7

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
    )
```