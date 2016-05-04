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

* Allow a column with no name

....

* Allow a column with no name
* Simple name generator
* Random name generator
* Reject the query and require an AS
* Wrap the expression in quotes
* Implementation specific naming, i.e. Java object name




## Database platforms

The default behaviour on each of the platforms in Cosmopterix is as follows:

### MariaDB and MySQL

    -ra -> -ra
    (ra+dec) -> (ra+dec)

### PostgreSQL

    -ra -> ?column?
    (ra+dec) -> ?column?

### SQL Server 

   -ra -> No column name
   (ra+dec) ->  No column name

