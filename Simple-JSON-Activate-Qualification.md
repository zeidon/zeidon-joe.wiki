JSON can be used to create activate qualification.  Following samples are based on the Order LOD from the Northwind application.

## Simple qualification by attribute

```json
{
    "OrderId": 10
}
```

Generates the following SQL:
```sql
SELECT ORDERID, ORDERDATE, SHIPPEDDATE, REQUIREDDATE, FREIGHT, SHIPNAME, SHIPADDRESS, SHIPCITY, SHIPREGION, SHIPPOSTALCODE,
       SHIPCOUNTRY, EMPLOYEEID, CUSTOMERID, SHIPPERID
FROM  orders
WHERE orders.ORDERID = 10;
```

## Simple qualification by multiple attribute values.
Values are 'or'd together.

```json
{
    "OrderId": [ 10, 11, 12 ]
}
```
Generates the following SQL:
```sql
SELECT ORDERID, ORDERDATE, SHIPPEDDATE, REQUIREDDATE, FREIGHT, SHIPNAME, SHIPADDRESS, SHIPCITY, SHIPREGION, SHIPPOSTALCODE,
       SHIPCOUNTRY, EMPLOYEEID, CUSTOMERID, SHIPPERID
FROM  orders
WHERE  ( orders.ORDERID = 10 OR orders.ORDERID = 11 OR orders.ORDERID = 12 ) ;
```

## Qualification using multiple attributes

Multiple attribute qualifications will be 'and'd together.

```json
{
    "OrderDate": "2016-12-01",
    "ShippedDate": "2016-12-01"
}
```

Generates the following SQL:
```sql
SELECT ORDERID, ORDERDATE, SHIPPEDDATE, REQUIREDDATE, FREIGHT, SHIPNAME, SHIPADDRESS, SHIPCITY, SHIPREGION, SHIPPOSTALCODE,
       SHIPCOUNTRY, EMPLOYEEID, CUSTOMERID, SHIPPERID
FROM  orders
WHERE orders.ORDERDATE = '2016-12-01' AND orders.SHIPPEDDATE = '2016-12-01';
```

## Qualification using multiple attributes with OR

Multiple attribute qualifications can be 'or'd using the '$or' field name.

```json
{
    "$or": [ { "OrderDate": "2016-12-01" }, { "ShippedDate": "2016-12-01" } ]
}
```

Generates the following SQL:
```sql
SELECT ORDERID, ORDERDATE, SHIPPEDDATE, REQUIREDDATE, FREIGHT, SHIPNAME, SHIPADDRESS, SHIPCITY, SHIPREGION, SHIPPOSTALCODE,
       SHIPCOUNTRY, EMPLOYEEID, CUSTOMERID, SHIPPERID
FROM  orders
WHERE  ( orders.ORDERDATE = '2016-12-01' OR orders.SHIPPEDDATE = '2016-12-01' ) ;
```
## Using operators other than '='.

To use an operator other than "=", use $lt, <, $gt, >, $neq, etc.

```json
{
    "OrderDate": { ">": "2016-12-01" }, 
    "ShippedDate": { "$gt": "2016-12-01" }
}
```

Generates the following SQL:
```sql
SELECT ORDERID, ORDERDATE, SHIPPEDDATE, REQUIREDDATE, FREIGHT, SHIPNAME, SHIPADDRESS, SHIPCITY, SHIPREGION, SHIPPOSTALCODE,
       SHIPCOUNTRY, EMPLOYEEID, CUSTOMERID, SHIPPERID
FROM  orders
WHERE orders.ORDERDATE > '2016-12-01' AND orders.SHIPPEDDATE > '2016-12-01';
```
