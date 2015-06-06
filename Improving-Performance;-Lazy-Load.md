Entities in a LOD can be flagged as Lazy Load.  Lazy Load entities will not be loaded from the DB unless they are explicitly referenced through a view.  To set an entity as Lazy Load, right-click on an entity in the LOD tool and turn on the Lazy Load checkbox:

![SetLazyLoad](images/SetLazyLoad.png?raw=true)

    // Load a professor from the DB.  Does not load the ScheduledClass entity.
    val professor = task.Professor activateWhere( _.Professor.Id = 10 )
    
    // Following forces the ScheduledClass entities to be loaded.
    println( "Number of classes taught by professor = " + professor.ScheduledClass.count )

### When to Use Lazy Load
Specify Lazy Load for entities that are rarely used.  If it is expected that an entity will be used then it would be better to use other techniques for improving performance (like Joins or Cached Entities).

### Lazy Load with Serialization
Serializing an OI will NOT force a Lazy Load entity to be loaded.

    // Load a professor from the DB.  Does not load the ScheduledClass entity.
    val professor = task.Professor activateWhere( _.Professor.Id = 10 )
    
    // Write the professor to a temp file.  Does NOT force lazy load.
    val filename = professor.serializeOi.asJson().toTempFile()

    // Reload the professor from the temp file.
    val professor2 = task.deserializeOi.asJson().fromFile( filename ).activateFirst()
    
    // Following forces the ScheduledClass entities to be loaded.
    println( "Number of classes taught by professor = " + professor2.ScheduledClass.count )
