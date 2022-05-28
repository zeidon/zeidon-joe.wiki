There are multiple ways to improve Zeidon run-time performance.
# Reducing Activation Time
* JDBC: Bind all variables.  This will use JDBC binding when executing SELECT statements.  Allows compiled SQL statements to be cached.
* **[Join tables](Improving-Performance;-Join-Tables).**  Loads multiple entities in a single SELECT statement by joining tables.
* **[Lazy Load](Improving-Performance;-Lazy-Load).**  Load specified entities only when they are referenced through a view.
* **[Asynchronous activate](Improving-Performance;-Asynchronous-Activates).**  Loads the OI in a background thread.
* **[OI caching](Improving-Performance;-OI-Caching)**.  Cache an OI the first time it is activated and don't load it again.
* Entity caching. Load all occurrences of an entity and store in a cache.  Subsequent activates will retrieve that entity type from the cache instead of the DB.
* **[Rolling Pagination](Improving-Performance;-Rolling-Pagination).**  Load root entities in a sequence of pages.
* Load from parent.  Specify a child entity with just an ID so that the ID can be retrieved from the parent table.
* Duplicate Entity Instances.  In some situations duplicate entity instances can be loaded from a cache instead of the DB.
* Load all matching entity types from a table in a [single select](Activing-LOD-Entities-with-a-single-select)

# Improve Cursor manipulation
* Hashkey attributes.  Stores attribute values in a hash map so that setting a cursor by value is executed in constant time.

# JVM settings.

## Interning Strings
The JOE caches all the LOD structures (i.e. the *.XOD files) when they are loaded.  This includes interning most of the strings.  For applications that have a large number of LODs you may want to increase the size of the string pool in the JVM using -XX:StringTableSize parameter.  See [this guide](http://java-performance.info/string-intern-in-java-6-7-8/) for more information on the performance implications.
