By default Zeidon activates a LOD with a separate SELECT statement for entity in the LOD.  Additional SELECT statements are required for each child of an entity.  This can result in a large number of SELECT statements to load a large LOD.

Instead, a user may specify in the LOD which entities should be joined together to be loaded in a single SELECT.  This can vastly reduce the number of statements that are executed.

### When To Join
In general, all child entities that have a max cardinality of 1 should be joined with their parents.  There is a button (see below) for specifying this.

A Child with higher cardinality can be joined with its parent if it has a small number of columns and/or small 