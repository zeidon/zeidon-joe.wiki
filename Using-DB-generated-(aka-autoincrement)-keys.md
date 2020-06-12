The following needs to be done to set up a Zeidon application for serial/autoincrement keys.

## 1. Create DB Handler specification without a genkey handler.

Run the TZTEDBLD tool; this edits the list of available DB Handlers for your Zeidon applications.  Create a DB Handler specification without a GenKey executable.  Here is a sample for MySQL:

![Screenshot](images/tztedbld.png?raw=true)

A specification without a GenKey handler tells JOE to let the DB handle it.

## 2. Update the Physical Environment

Edit the PE and update the DB Handler in the Data Source to use the new specification.  Rebuild all XODs.

## 3. Update the DB to use autoincrement for the ID columns

For example, in MySQL run:

```
ALTER TABLE [table] MODIFY COLUMN [id-col] INT auto_increment;
```
