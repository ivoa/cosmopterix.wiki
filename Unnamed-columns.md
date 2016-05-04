Unnamed columns occur when a query SELECT field contains an expression or function call, and does not name the resulting column with an AS alias.

For example:

    SELECT
        ra / 2
    FROM
        table
    WHERE
        ....

What should the column name be in the results ?

Should the response be uniform across the whole of the IVOA ?

If so, should we define the behaviour in the ADQL standard ?

Options:

1 Allow a column with no name

    ra / 2 => ''

1 Simple name generator

    ra / 2 => 'COL_1'

1 Random name generator

    ra / 2 => 'ahblwwnbtm'

1 Reject the query and require an AS

    ra / 2 => AS xyz

1 Wrap the expression in quotes

   ra / 2 => "ra / 2"

1 Implementation specific naming, i.e. Java object name

    ra / 2 => net.sf.jsqlparser.expression.InverseExpression@8cae..

1 Do what TopCat does

    Adopt the behaviour of TopCat as the standard.

Each of these has advantages and disadvantages.





The default behaviour on each of the platforms in Cosmopterix is as follows:

