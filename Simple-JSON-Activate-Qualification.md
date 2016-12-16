JSON can be used to create activate qualification.  Following samples are based on the Order LOD from the Northwind application.

## Simple qualification by Attribute


```json
{
    OrderId: 10
}
```

## Simple qualification by multiple attribute values.

`{
    OrderId: [ 10, 11, 12 ]
}`

## Qualification using multiple attributes

`{
    OrderDate: "2016-12-01",
    ShippedDate: "2016-12-01"
}`

