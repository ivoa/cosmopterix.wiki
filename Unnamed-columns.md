Unnamed columns occur when a query SELECT field contains an expression or function call, and does not name the resulting column with an AS alias.

For example:

    SELECT
        ra / 2
    FROM
        table
    WHERE
        ....

* What should the column name be in the results ?
* Should the response be uniform across the whole of the IVOA ?
* If so, should we define the behaviour in the ADQL standard ?

## Options

* Allow a column with no name

    ra / 2 => ''

* Simple name generator

    ra / 2 => 'COL_1'

* Random name generator

    ra / 2 => 'ahblwwnbtm'

* Reject the query and require an AS

    ra / 2 => AS xyz

* Wrap the expression in quotes

   ra / 2 => "ra / 2"

* Implementation specific naming, i.e. Java object name

    ra / 2 => net.sf.jsqlparser.expression.InverseExpression@8cae..

* Use the behaviour of TopCat as the basis for the standard.

Each of these has advantages and disadvantages.

The simplest is probably reject the query and require an `AS`. The problem with this approach is how many issues will this cause for our existing users who are used to using more forgiving platforms.  

Allowing a column with no name may cause issues downstream. Does VOTable allow `FIELD`a with no name ? What happens when we import the results into an applications like TopCat, or if we importing the VOTable back into another TAP service.

If a downstream VO application like TopCat is going to rename empty columns, then should the TAP/ADQL service do the same ?

If we rename empty columns, then should we use the same algorithm(s) across all of the VO services and applications ?

Using a random name generator means the system is lenient on users who don't name expressions, but at the same time it encourages users to use an `AS` alias to make their results readable.

Using a systematic name generator such as 'COL_n' works for a single query and result table. However, if we take the results of our initial query and combine them in a new query, the naming scheme can work against us.

If our initial query produces a column called `COL_1`:

    SELECT
        ra / 2
    FROM
        table
    WHERE
        ....

If we run a new query on the results from the first query:

    SELECT
        COL_1 / 2,
        COL_1
    FROM
        table
    WHERE
        ....

We either get a duplicate `COL_1`, or we get `COL_2` in the first column and `COL_1` in the second, or we start to create derived names such as `COL_1_1` for the first column.

Using the expression as the column name was a popular options with our scientists, particularly for simple examples like `ra / 2`, as it provides a simple mechanism for showing the history of where a calculated value came from.

However, this approach can descend into unreadable chaos once we start to build up complex expressions querying the results of previous queries.

If we start with:

    SELECT
        ra / 2
    FROM
        table
    WHERE
        ....

If we run a new query on the results from the first query:

    SELECT
        "ra / 2" + 1
    FROM
        table
    WHERE
        ....

and so on:

    SELECT
        "\"ra / 2\" + 1" * 2
    FROM
        table
    WHERE
        ....



## Existing behaviour

The default behaviour on each of the platforms in Cosmopterix is as follows:

### MariaDB and MySQL
MariaDB and MySQL use the expression as the column name.

    -ra -> -ra
    (ra+dec) -> (ra+dec)

* Is there a limit to this .. what if we have a very complex expression ?
* Can we create table columns with these names (CREATE TABLE probably not, what about SELECT INTO ) ?

### PostgreSQL
PostgreSQL uses a special name, `?column?`, to indicate an unnamed column.

    -ra -> ?column?
    (ra+dec) -> ?column?

* Can we create table columns with these names (CREATE TABLE probably not, what about SELECT INTO ) ?
* Can we have duplicate column names in VOTable ?

### SQL Server 
SQL Server returns columns with no name.

    -ra -> ''
    (ra+dec) ->  ''

* Can we create table columns with no names (CREATE TABLE probably not, what about SELECT INTO ) ?
* Can we have unnamed columns in VOTable ?


### TBD
* Oracle
* HSQLDB
* Derby

