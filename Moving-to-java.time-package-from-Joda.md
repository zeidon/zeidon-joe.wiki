# Moving to java.time

Early versions of Java did not have an effective package for dealing with DateTimes.  Joda was a package created to fill this void and Zeidon JOE has used Joda from the beginning.  However, most of the concepts of Joda were added to Java 8 and Joda is no longer needed.  Zeidon 2.0 moved from Joda's DateTime to java.time.ZonedDateTime; all timestamps in JOE are stored as a ZonedDateTime.

Replacing Joda in the JOE will potentially break client code.  The following are the areas that might need to be updated, in order of likelyhood.

## Update Java EditString in Domains

The format characters for Java's formatter are slightly different from Joda.  You may have to update the Java EditString in DateTime domains.  The following are known issues:

| Description  | Joda Format | Java Format  | Old example  | New example  |
|---|---|---|---|---|
| Day of week  | dddd  | EEEE  |   |   |
| am/pm  | aa  | a  | dd/MM/yyyy HH:mm:ss.SSS aa | dd/MM/yyyy HH:mm:ss.SSS a |
| Fractions of seconds  | S  | S or SSS  | HH:mm:ss.SSS | HH:mm:ss[.S][.SSS]  |
|   |   |   |   |   |


## Replace Joda DateTime with ZonedDateTime in Code

Generated Java uses strings so it does not have to be updated.  For other Java code, it is usually enough to do a text search/replace.  See the script `scripts/convert-deprecated-code/upgrade-to-java.time.sh` for a more complete list of changes but the following will capture most changes:

```
sed -i 's/import org.joda.time.DateTime;/import java.time.ZonedDateTime;/g' [java_files]
sed -i 's/\bDateTime\b/ZonedDateTime/g' [java_files]
```

### ZonedDateTime from string

```
ZonedDateTime.parse( dateString )
```

## Update DateTimeFormatter in Custom Domain Code

Joda's DateTimeFormatter could handle a list of formats, which would allow domains to parse multiple styles of dates, e.g. yyyy-MM-dd or MM-dd-yyyy.  The java.time.DateTimeFormatter can only handle one.  To bridge this gap a new Zeidon class was created: DomainDateTimeFormatter.  Custom domains should use this instead of java.time.DateTimeFormatter.