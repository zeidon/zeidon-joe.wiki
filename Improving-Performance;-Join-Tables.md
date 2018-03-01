By default Zeidon activates a LOD with a separate SELECT statement for entity in the LOD.  Additional SELECT statements are required for each child of an entity.  This can result in a large number of SELECT statements to load a large LOD.

Instead, a user may specify in the LOD which entities should be joined together to be loaded in a single SELECT.  This can vastly reduce the number of statements that are executed.

### When To Join
In general, all child entities that have a max cardinality of 1 should be joined with their parents.  See below for specifying joins for all such relationships.  A Child with higher cardinality can be joined with its parent if it has a small number of columns and/or max cardinality.

Note that it is possible to have multiple subobjects to be loaded with different joins.

### When Not To Join
For child entities with max cardinality of 1 do not specify a join if the relationship is sparse (e.g. few child entities will be loaded).  The overhead of joining the table is costlier than executing a rare SELECT.

For other child entities, do not join tables that would end up with a lot of duplicate rows.  E.g. don't join two sibling children with their parent or join multiple levels of entities.

### How to Specify a Join

#### LOD Tool
Joins are set in the LOD tool and are specified per database.  In the LOD tool select "File/Save LOD with other database..." then click the "Set DBH Info..." button.  For every entity that you want to join select "Activate by joining with parent" like this:

![SpecifyJoin](images/SpecifyJoin.png?raw=true)

To automatically join all entities with max cardinality of 1 click the "Set x:1" button.  Don't forget to save your LOD.

#### Zeidon Properties file (e.g. zeidon.ini)

You can specify that all 1-to-1 relationships should automatically be joined by adding the following to the DB section of the properties file:

```
[Northwind.MySql.jdbc.mysql]
JoinAll1to1Relationships=true
```

### Example
In the above example using this qualification:

    val prof = new View( task ) basedOn( "Professor" )
    // Activate all professors with Name = "Jim".
    prof.activateWhere( _.Professor.Name = "Jim" )

The following SQL is generated to load the root (Professor) and Advisee entities WITHOUT join:

    SELECT professor.id, professor.name
    FROM  professor 
    WHERE professor.name = 'Jim';
    
    SELECT student.id, student.name, student.fk_id_professor
    FROM student
    student.fk_id_professor = ?;

This is the generated SQL with the join specified:

    SELECT professor.id, professor.name, student.id, student.name, student.fk_id_professor
    FROM  professor LEFT JOIN
          student ON student.fk_id_professor = professor.id;
    WHERE professor.name = 'Jim';
