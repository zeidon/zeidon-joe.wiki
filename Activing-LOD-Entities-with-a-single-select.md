Starting with version 2.1, to increase performance, it is possible to configure Zeidon to activate all LOD entities of a single type with a single select.  

# Explanation

To explain this consider the following example LOD:

![image](https://user-images.githubusercontent.com/1933757/170839747-5d7ea152-c290-4059-a763-417b3403a706.png)

When this LOD is activated the default execution will first select all the A's:

```
select * from table_a;
```

Then for each instance of A a select will be made for the B's:

```
select * from table_b where table_b.fk_id = 1;
select * from table_b where table_b.fk_id = 2;
select * from table_b where table_b.fk_id = 2;
```

Then the same will happen for each C:

```
select * from table_c where table_c.fk_id = 101;
etc...
```

If there are 5 instances of A, and each A has 3 B's, then there will be 15 total select statements for C.  

When the Single Select is turned on, Zeidon will load each entity type (A, B, and C) with a single select.  Loading A would be the same, but there would be a single select for B:

```
select * from table_b where table_b.fk_id in (1, 2, 3, 4, 5)
```

Same for the C's:

```
select * from table_c where table_c.fk_id in (101, 102, 103, 104, ...)
```

For deep LODs this can significantly cut down the number of select statements executed.

# Turning On the Configuration

Single select can be turned on for any single LOD Entity by updating DB Handler Information when saving the LOD with a DB.  The following turns on single select for the "User" entity:

![image](https://user-images.githubusercontent.com/1933757/170840129-f92ec46f-140c-45f7-b3b7-ae405dbf4de7.png)

Single Select can be turned on for all activates by default by setting a flag in `zeidon.ini`:

```
[APP-NAME]
;; Indicates whether all entities of a single type in a LOD should be activated in a single select.
;; NOTE: changing this will effect all the tests!
ActivateWithSingleSelect=Y
```
