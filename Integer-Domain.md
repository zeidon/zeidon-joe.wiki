# IntegerDomain

## Java Constraint Rule

You can specify specific constraints for an IntegerDomain to further validate the integer value:

 * **Range** - If the constraint is specified as `#1..#2` then valid integer values for this domain must fall in the range of #1 to #2.  Example: `5..10` restricts values to integers 5,6,7,8,9, and 10.
 * **Between** - If the constraint is specified as `low OP1 x OP2 high` then a valid integer must between the low value and the high value.  The OPs may be '<' or '<='.  Note that 'x' is the literal 'x'.  Example: `100 < x <= 200` restricts values to greater than 100 and less than or equal to 200.