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
SQL> create pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora' from spfile;   (TO ANY LOCATION)

SQL> create pfile from spfile;        (TO DEFAULT LOCATION /DBS)

File created.

                                                            HOW TO RESOLVE THIS ERROR (TABLESPACE'S HAVE LESS SPACE)

SQL> conn poco/poco
Connected.
SQL> create table t1
  2  (
  3  name varchar2(20),
  4  sal number(6));
create table t1
*
ERROR at line 1:
ORA-00604: error occurred at recursive SQL level 1
ORA-01655: unable to extend cluster SYS.C_OBJ# by 128 in tablespace SYSTEM

SQL> select TABLESPACE_NAME,FILE_ID,FILE_NAME,BYTES/1024/1024 as size_mb from dba_data_files;

TABLESPACE_NAME         FILE_ID FILE_NAME                                                                 SIZE_MB
-------------------- ---------- ---------------------------------------------------------------------- ----------
SYSTEM               ########## /u01/app/oracle/oradata/PROD/system01.dbf                                     325
SYSAUX               ########## /u01/app/oracle/oradata/PROD/sysaux01.dbf                                     325
UNDOTBS1             ########## /u01/app/oracle/oradata/PROD/undotbs01.dbf                                    221
USERS                ########## /u01/app/oracle/oradata/PROD/users01.dbf                                      500
TEXAS                ########## /u01/app/oracle/oradata/PROD/texas01.dbf                                     2048

5 rows selected.

SQL> alter database datafile'/u01/app/oracle/oradata/PROD/system01.dbf' resize 2G;

Database altered.

SQL> alter database datafile'/u01/app/oracle/oradata/PROD/users01.dbf' resize 2G;

Database altered.

SQL> select TABLESPACE_NAME,FILE_ID,FILE_NAME,BYTES/1024/1024 as size_mb from dba_data_files;

TABLESPACE_NAME         FILE_ID FILE_NAME                                                                 SIZE_MB
-------------------- ---------- ---------------------------------------------------------------------- ----------
SYSTEM               ########## /u01/app/oracle/oradata/PROD/system01.dbf                                    2048
SYSAUX               ########## /u01/app/oracle/oradata/PROD/sysaux01.dbf                                     325
UNDOTBS1             ########## /u01/app/oracle/oradata/PROD/undotbs01.dbf                                    221
USERS                ########## /u01/app/oracle/oradata/PROD/users01.dbf                                     2048
TEXAS                ########## /u01/app/oracle/oradata/PROD/texas01.dbf                                     2048

5 rows selected.

************************************************************************FLASHBACK************************************************************************


**_FLASHBACK _**- Flashback is a set of features that allows users to view and restore data to a previous point in time without using traditional backups.

Flashback Types-----

Transactional →                  Row history → Uses Timestamp
Table →                          Table recovery → Recycle Bin (for drop)
Database →                       Full DB recovery → Uses SCN, & Restore Point

**RESTORE POINT-**   Restore Point is a named marker for a specific point in time (SCN) that you can use to quickly return the database to that exact state using Flashback Database.

Normal Restore Point - Normal restore point is a reference point in time, but recovery depends on availability of flashback logs and undo data.

Guaranteed Restore Point -            It does NOT rely on redo/undo absence.
                                      It specifically ensures flashback logs are preserved.

                                     Guaranteed restore point ensures flashback by retaining required flashback logs until the restore point is dropped.

**********************************************************HOW TO START DATABASE THROUGH PFILE************************************************************

SQL> startup pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs/initorcl.ora';
ORACLE instance started.

Total System Global Area 1862268160 bytes
Fixed Size		    8897792 bytes
Variable Size		 1140850688 bytes
Database Buffers	  704643072 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter pfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string

                                                         HOW TO CHANGE ARCHIVE LOG LOCATION

SQL> show parameter reco;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
db_recovery_file_dest		     string	 /u01/app/oracle/fast_recovery_
						 area
db_recovery_file_dest_size	     big integer 8256M
db_unrecoverable_scn_tracking	     boolean	 TRUE
recovery_parallelism		     integer	 0
remote_recovery_file_dest	     string

SQL> alter system set db_recovery_file_dest='/u02' scope=spfile;

System altered.

[root@localhost /]# chown -R oracle:oinstall /u02
[root@localhost /]# chmod -R 775 /u02

SQL> shu immediate
ORA-01507: database not mounted


ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1862268160 bytes
Fixed Size		    8897792 bytes
Variable Size		 1140850688 bytes
Database Buffers	  704643072 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.

[root@localhost /]# su oracle
[oracle@localhost /]$ cd /u02
[oracle@localhost u02]$ ll
total 0
drwxrwxr-x. 2 oracle oinstall 23 Mar 31 12:38 important_locations
drwxr-x---. 3 oracle oinstall 24 Apr 23 11:52 ORCL
[oracle@localhost u02]$ cd ORCL
[oracle@localhost ORCL]$ ll
total 0
drwxr-x---. 3 oracle oinstall 24 Apr 23 11:52 archivelog
[oracle@localhost ORCL]$ cd archivelog/
[oracle@localhost archivelog]$ ll
total 0
drwxr-x---. 2 oracle oinstall 6 Apr 23 11:52 2026_04_23

                                                    HOW TO MOVE TABLE FROM TABLESPACE TO NEW TABLESPACE

ALTER TABLE T1 MOVE TABLESPACE SOHAIL;

1. HOW CAN I CHECK ONLY THE STATUS IN EXPDP PROMPT?
ANS- Export> STATUS

2. DIFFERENCE BETWEEN STOP_JOB AND STOP_JOB=IMMEDIATE IN EXPDP
ANS- STOP_JOB (NORMAL STOP)
     Asks the job to stop gracefully
     Waits for current operations to complete
     Safely checkpoints progress
     Takes a little time to stop

STOP_JOB=IMMEDIATE (FORCED STOP)
    Stops the job immediately
    Does NOT wait for current task to finish
    Forces worker processes to terminate

3.PROCESS NAMES THAT WORK DURING EXPDP/IMPDP BACKUP
ANS- MASTER PROCESS
     WORKER PROCESSES
     CLIENT PROCESS
     QUEUE / COORDINATION PROCESSES

4. DIFFERENCE BETWEEN INCLUDE AND EXCLUDE IN EXPDP / IMPDP
ANS- INCLUDE - specifies ONLY the objects you want to export/import
               expdp system/password full=y include=TABLE

EXCLUDE - EXCLUDE specifies objects you want to skip
          expdp system/password full=y exclude=INDEX

5. CONTENT=METADATA_ONLY IN EXPDP / IMPDP
ANS- It exports ONLY the structure (DDL) of database objects.
     expdp system/password full=y content=metadata_only

6. PARALLEL OPTION IN EXPDP / IMPDP (DATA PUMP)   
ANS- PARALLEL is used in Data Pump to run multiple worker processes at the same time to speed up export or import.
     expdp system/password full=y parallel=4 dumpfile=exp%U.dmp logfile=exp.log
     impdp system/password full=y parallel=4 dumpfile=exp%U.dmp logfile=imp.log

If PARALLEL=4:

4 worker processes (DM00, DM01, DM02, DM03)
Work is divided among them
Faster export/import

7. PARFILE (PARAMETER FILE) IN EXPDP / IMPDP
ANS- A PARFILE (parameter file) is a text file that stores Data Pump parameters so you don’t have to type a long command every time.
     vi exp.par
     Add parameters inside file
FULL=Y
DUMPFILE=exp%U.dmp
LOGFILE=exp.log
DIRECTORY=DATA_PUMP_DIR
PARALLEL=4
CONTENT=ALL

expdp system/password parfile=exp.par

8. KILL_JOB IN EXPDP / IMPDP
ANS- KILL_JOB is a Data Pump command used to permanently terminate and remove a Data Pump job.
     expdp poco/poco attach=SYS_EXPORT_FULL_01
     Export> KILL_JOB