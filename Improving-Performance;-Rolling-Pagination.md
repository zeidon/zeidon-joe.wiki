Rolling pagination indicates that the root entity will be activated from the DB in pages.  When looping through the entities, the cursor will automatically load the next page when it iterates to the end of the current page.  The following example will load all the Student entities in pages of 100 students.

```scala
        // Scala
        val students = new View( task ) basedOn "Student"
        students.buildQual
                .withRollingPagination( 100 )
                .activate()

        students.Student.each {
            // Do something here.
        }
```

Without the ".withRollingPagination" the activate will attempt to load all the students at once.

Note that when the cursor is finished iterating through a page it is discarded and eligible for garbage collection.