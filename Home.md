******************************************************____Welcome to the Important-Points wiki!____******************************************************

1. we can offline tablespaces --      USERS , SYSAUX
   we can not offline tablespaces --  SYSTEM , UNDO , TEMP

2.**FRA **  Fast Recovery Area stores control file copies, archive logs, flashback logs, and RMAN backup files, and Oracle manages them automatically.

3. **BIG SIZE TABLESPACE & SMALL SIZE TABLESPACE** - WE CAN ADD MULTIPLE DATAFILES INTO SMALL TABLESPACE BUT WE CAN NOT ADD DATAFILES INTO BIG SIZE TABLESPACE.

4. **SYNONYM** - In Oracle, a synonym is an alias name given to a database object like a table, view, or procedure. It is mainly used to simplify object access and hide the actual object name or schema.

There are two types of synonyms:

Private synonym – used by a specific user
Public synonym – accessible to all users

Synonyms do not provide security or permissions; they only act as an alternate name.

**_VIEW _**- A view is a virtual table in Oracle created using a SQL query. It does not store data physically; it shows data from base tables.

             Types of views:

             **Normal View** – Does not store data, always shows live data from tables.
             **Materialized View** – Stores data physically and needs refresh for updated data.

_**INDEX**_  AN INDEX IS A DATABASE OBJECT THAT IMPROVES THE SPEED OF DATA RETRIEVAL FROM A TABLE BY PROVIDING QUICK ACCESS TO ROWS, WITHOUT SCANNING THE  FULL TABLE

B-TREE INDEX:
                 Used for high cardinality columns (columns with many distinct or unique values).
                 Commonly used for columns like EMPNO, ROLLNO, MOBILE NUMBER, AADHAR NUMBER, MAC ADDRESS.

BITMAP INDEX:
                 Used for low cardinality columns (columns with few distinct values).
                 Best suited for columns like GENDER, DEPARTMENT, STATUS.

_**SET TIME ON**: 
                  IT IS USED TO SHOW TIME ON SCREEN

KEY DIFFERENCE (VERY IMPORTANT):

                                TERM                TYPE              LEVEL                  PURPOSE
                               
                                SYS                 DB USER           HIGHEST DB             Core Database Control(SUPER USER OF ORACLE DATABASE)
                              SYSTEM                DB USER           ADMIN                  Day-to-day admin(Administrative, but less powerful than SYS)
                              ORACLE                OS USER           OS LEVEL               RUNS ORACLE SOFTWARE(This is a Linux operating system user)
                               ROOT                 OS USER           HIGHEST OS             Full System Control(Superuser of the operating system (Linux))


***********************************************************HOW TO CREATE PFILE FROM SPFILE**********************************************************

SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileorcl.ora
SQL> create pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora' from spfile;

File created.
