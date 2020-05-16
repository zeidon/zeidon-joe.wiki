# Moving to java.time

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


## Updating DateTimeFormatter in Domain Code