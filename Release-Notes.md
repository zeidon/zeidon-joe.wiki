# 2.1.0
   * Finished implementing activation with a [single select](Activing-LOD-Entities-with-a-single-select).
   * Fixed bug: the OI.isUpdated flag is now reset to false after a commit.
   * Fixed bug that allowed a commit of entities under a read-only subobject root.
   * Refactored REST and HTTP code into their own subprojects.
   * Added Javascript build and deploy infrastructure.
   * A lot of changes to Javascript code to make the JS OE closer to JOE.

# 2.0.0
JOE 2.0 has potentially breaking changes.
   * Removed Joda datetime package and replaced it with the standard Java 8 java.time package.  [[See here for help|Moving-to-java.time-package-from-Joda]] in updating your projects to java.time.
   * Fixed bug in copyAttributes that was attempting to copy null attributes even though flag indicated not to.
   * Change up how INI file is located; for default configuration the environment variable ZEIDON_INI now overrides all.

   Non-breaking changes:
   * No longer require "version" attribute in serialized JSON.  We might not ever go to a version 2.

   Scala:
   * Refactored Task and made DynamicTask deprecated. New Scala code should use com.quinsoft.zeidon.scala.Task.

# 1.8.0
   * XML serializer: don't write derived attributes by default; can be changed via `serializer.setWriteDerivedAttributes( true )`.

# 1.7.0
   * Major update to how linked instances are stored internally to fix temporal entity bugs.
   * Do not perform validation of read-only (AKA display-only) subobjects that have a root that is include-only.
   * Do not commit read-only subobjects even if they are linked with updated instances.
   * Fix: commit all attributes, including hidden ones, for linked instances.
   * Fix: Don't attempt to sort hidden entities using the attribute values because it can cause a NullCursorException.  Hidden entities are assumed to come after non-hidden entities.

# 1.6.0
   * Multiple updates to support TypeScript generation.
   * The name of the initialization file (aka zeidon.ini) can be specified at runtime via the ZEIDON_INI envvar.
   * Added support for OpenSQL (i.e. free-form SQL).
   * JDBC connection string can specify username/password.
   * Support for case-insensitive JSON/XML deserialization.
   * Better blob support for serialization.
   * Fix: bound attributes bug.

# 1.5.0
   * **Fixed bug that allowed attributes to be updated in entities that did not have update flag set.  This may cause some runtime errors.**
   * REST server using Scalatra.
   * Created TypeScript XOD generator.
   * SQL fix: when searching for NULL, also search for empty string ("").
   * Initialize work attributes for every create, even when loading from the db.
   * Set checkNullString to true for system tasks.
   * If double domain is set to NaN it is automatically converted to null.
   * Added string interpolation.  See [javadoc](http://zeidon.github.io/zeidon-joe/javadoc/1.5/joe/com/quinsoft/zeidon/TaskQualification.html#interpolate-java.lang.String-java.util.Map-) for more.
   * Upgraded Scala version to 2.12.
   * Upgraded to Apache Commons Configuration2, which makes .ini keys case-insensitive.
   * Add QuoteNames INI/property setting to quote table names to support names with spaces.
   * Automatically set create/update timestamps in tables with attribute names of DbCreateTimestamp and DbUpdateTimestamp.
   * Column binding is now default and can be overridden with BindAllValues config value.  (Previously binding was the default only if DEBUG logging was turned off.)
   * Added config value JoinAll1to1Relationships to automatically join all 1-to-1 relationships during activate.
   * Updated REST logic to include commit.  There is now full support for HTTP REST server(s) using Sinatra.
   * Added Postgresql as a DB supported by default.
   * Domains NOW REQUIRE Name and JavaClass.  (It's possible that old, unused domains have never had JavaClass specified; those will now cause a runtime error.)
   * Added support for "open sql", which allows activation using ad hoc SQL instead of Zeidon-generated SQL.

# 1.4.1
   * Removed log4j and switched to slf4j.  Zeidon applications must now include log4j (or similar loggers like logback) in their dependencies.  See  [test pom](https://github.com/zeidon/zeidon-joe/blob/current-dev/zeidon-tests/pom.xml) for an example.
   * scala.View is no longer a case class--it doesn't make sense because it is mutable.  Does not require a code change but does require a recompile of Zeidon Scala clients.
   * Bumped up Scala version to 2.11.8.
   * Added [JSON qualification](Simple-JSON-Activate-Qualification).

# 1.4.0
   * Requires Java 8 to compile.
   * Bug fixes.  See 1.4.0 [closed issues](https://github.com/zeidon/zeidon-joe/milestone/1?closed=1).