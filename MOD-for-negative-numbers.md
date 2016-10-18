A set of tests to see how the database platforms handle negative values for the modulo function.

In response to a question raised on the mailing list.

> A quick search in the SQL standard discussions online seems to point out
> that A%B=R is valid with R having the same sign as A and ABS(R) being
> smaller than ABS(B), plus the counter check that A=B*K+R where K is some
> integer value (out of A/B).

http://mail.ivoa.net/pipermail/dal/2016-July/007551.html

## PostgreSQL

PostgreSQL requires both parameters to be integers.

    SELECT
        id,
        decl,
        mod( decl::int,  5),
        mod(-decl::int,  5),
        mod( decl::int, -5),
        mod(-decl::int, -5)
    FROM
        alpha_source
    WHERE
        id >= 0
    AND
        id <= 10
    ;

| id | decl | mod | mod | mod | mod |
|---:|-----:|----:|----:|----:|----:|
|  1 |    0 |   0 |   0 |   0 |   0 |
|  2 |    1 |   1 |  -1 |   1 |  -1 |
|  3 |    2 |   2 |  -2 |   2 |  -2 |
|  4 |    3 |   3 |  -3 |   3 |  -3 |
|  5 |    4 |   4 |  -4 |   4 |  -4 |
|  6 |    5 |   0 |   0 |   0 |   0 |
|  7 |    6 |   1 |  -1 |   1 |  -1 |
|  8 |    7 |   2 |  -2 |   2 |  -2 |
|  9 |    8 |   3 |  -3 |   3 |  -3 |
| 10 |    9 |   4 |  -4 |   4 |  -4 |

## MySQL, MariaDB

MySQL and MariaDB produce the same results.

    SELECT
        id,
        decl,
        mod( decl,  5),
        mod(-decl,  5),
        mod( decl, -5),
        mod(-decl, -5)
    FROM
        alpha_source
    WHERE
        id >= 0
    AND
        id <= 10
    ;

| id | decl | mod(decl, 5) | mod(-decl, 5) | mod(decl, -5) | mod(-decl, -5) |
|---:|-----:|----:|----:|----:|---:|
|  1 |    0 |   0 |  -0 |   0 | -0 |
|  2 |    1 |   1 |  -1 |   1 | -1 |
|  3 |    2 |   2 |  -2 |   2 | -2 |
|  4 |    3 |   3 |  -3 |   3 | -3 |
|  5 |    4 |   4 |  -4 |   4 | -4 |
|  6 |    5 |   0 |  -0 |   0 | -0 |
|  7 |    6 |   1 |  -1 |   1 | -1 |
|  8 |    7 |   2 |  -2 |   2 | -2 |
|  9 |    8 |   3 |  -3 |   3 | -3 |
| 10 |    9 |   4 |  -4 |   4 | -4 |

## Apache Derby

Apache Derby requires both parameters to be integers.

    SELECT
        id,
        decl,
        mod(CAST( decl AS INTEGER),  5),
        mod(CAST(-decl AS INTEGER),  5),
        mod(CAST( decl AS INTEGER), -5),
        mod(CAST(-decl AS INTEGER), -5)
    FROM
        alpha_source
    WHERE
        id >= 0
    AND
        id <= 10
    ;

| ID | DECL | 3 | 4 | 5 | 6|
|---:|-----:|----:|----:|----:|---:|
|  1 | 0.0 | 0 |  0 | 0 |  0 |
|  2 | 1.0 | 1 | -1 | 1 | -1 |
|  3 | 2.0 | 2 | -2 | 2 | -2 |
|  4 | 3.0 | 3 | -3 | 3 | -3 |
|  5 | 4.0 | 4 | -4 | 4 | -4 |
|  6 | 5.0 | 0 |  0 | 0 |  0 |
|  7 | 6.0 | 1 | -1 | 1 | -1 |
|  8 | 7.0 | 2 | -2 | 2 | -2 |
|  9 | 8.0 | 3 | -3 | 3 | -3 |
| 10 | 9.0 | 4 | -4 | 4 | -4 |

## HyperSQL

HyperSQL produces the same results.

    SELECT
        id,
        decl,
        mod( decl,  5),
        mod(-decl,  5),
        mod( decl, -5),
        mod(-decl, -5)
    FROM
        alpha_source
    WHERE
        id >= 0
    AND
        id <= 10
    ;

| ID | DECL | C3 | C4 | C5 | C6|
|---:|-----:|----:|----:|----:|---:|
|  0 |  0.0E0 | 0 |  0 | 0 |  0
|  1 |  1.0E0 | 1 | -1 | 1 | -1
|  2 |  2.0E0 | 2 | -2 | 2 | -2
|  3 |  3.0E0 | 3 | -3 | 3 | -3
|  4 |  4.0E0 | 4 | -4 | 4 | -4
|  5 |  5.0E0 | 0 |  0 | 0 |  0
|  6 |  6.0E0 | 1 | -1 | 1 | -1
|  7 |  7.0E0 | 2 | -2 | 2 | -2
|  8 |  8.0E0 | 3 | -3 | 3 | -3
|  9 |  9.0E0 | 4 | -4 | 4 | -4
| 10 | 10.0E0 | 0 |  0 | 0 |  0

## Oracle

Oracle produces the same results.

    SELECT
        id,
        decl,
        mod( decl,  5),
        mod(-decl,  5),
        mod( decl, -5),
        mod(-decl, -5)
    FROM
        alpha_source
    WHERE
            id >= 0
        AND
            id <= 10
    ;

| ID | DECL | MOD(DECL,5) | MOD(-DECL,5) | MOD(DECL,-5) | MOD(-DECL,-5) |
|---:|-----:|----:|----:|----:|---:|
|  1 | 0 | 0 |  0 | 0 |  0 |
|  2 | 1 | 1 | -1 | 1 | -1 |
|  3 | 2 | 2 | -2 | 2 | -2 |
|  4 | 3 | 3 | -3 | 3 | -3 |
|  5 | 4 | 4 | -4 | 4 | -4 |
|  6 | 5 | 0 |  0 | 0 |  0 |
|  7 | 6 | 1 | -1 | 1 | -1 |
|  8 | 7 | 2 | -2 | 2 | -2 |
|  9 | 8 | 3 | -3 | 3 | -3 |
| 10 | 9 | 4 | -4 | 4 | -4 |

## SQLServer

SQLServer requires both parameters to be integers.

    SELECT
        id,
        decl,
        CAST( decl AS INTEGER) %  5,
        CAST(-decl AS INTEGER) %  5,
        CAST( decl AS INTEGER) % -5,
        CAST(-decl AS INTEGER) % -5
    FROM
        alpha_source
    WHERE
        id >= 0
    AND
        id <= 10
    ;


| id | decl |    |     |     |    |
|---:|-----:|---:|----:|----:|---:|
|  1 | 0.000000 | 0 |  0 | 0 |  0 |
|  2 | 1.000000 | 1 | -1 | 1 | -1 |
|  3 | 2.000000 | 2 | -2 | 2 | -2 |
|  4 | 3.000000 | 3 | -3 | 3 | -3 |
|  5 | 4.000000 | 4 | -4 | 4 | -4 |
|  6 | 5.000000 | 0 |  0 | 0 |  0 |
|  7 | 6.000000 | 1 | -1 | 1 | -1 |
|  8 | 7.000000 | 2 | -2 | 2 | -2 |
|  9 | 8.000000 | 3 | -3 | 3 | -3 |
| 10 | 9.000000 | 4 | -4 | 4 | -4 |

