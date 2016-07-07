A set of tests to see how the database platforms handle negative values for the modulo function.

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

