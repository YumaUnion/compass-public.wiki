### Purpose
The purpose of the Compass System is to provide modules that support the Business Office and the Human Resources Department of Yuma Union High School District.

### Backup Policy

  * Daily backup of everything except Archive done daily to local resources. 
  * Backups are then saved on an SMB/Windows share and YETC handles it from there.
  * Hourly copies of the Postgresql database are kept for 2 weeks locally, to handle a recent restore if necessary.  This is tested daily.

### Data Retention Policy

At this point, we have never archived or deleted any database data.  We have data from the previous 'Deer Valley' system back to 1995.
### Encryption Policy

  * All data transported between the Web Portal and the server is encrypted using HTTPS
  * All data transported between the Compass Client and the server is encrypted using SSH

### Information Sensitivity

  * Social Security numbers are never shown on reports or via emails.
  * The social security number can only be viewed by privileged users, including the Human Resources and Payroll Departments.
  * Social Security numbers are given to the following external entities, and only with encryption:
    * Arizona Department of Economic Security
    * Arizona State Retirement System
    * Arizona New Hire Reporting System
    * Plan With Ease
    * Social Security Administration
    * Ad hoc reports requested by anyone outside the HR, Payroll, or Business Offices must be approved by the pertinent department.

### Password Policy

Determined by YETC.  Compass authenticates to the YETC Active Directory with LDAP.
### Audit Trail
    Every update to the database is written into an audit trail. 
    For each insert/update/delete, the following is stored:
    Table Name
    Table ID
    Operation (I/U/D)
    User ID
    Data (shows the value of the record after the insert or update)
    Diff Data (shows the value of the record before the update or delete)
    Time Stamp of the change
    We have audit trail data back to 4/27/2011

### Coding Procedures
  * Code base is kept in a secure repository in the cloud
  * Coding changes must be reviewed and signed by another team member before the changes can move to production
  * Database build information is also kept in a secure repository in the cloud.
  * Database changes must be reviewed and signed by another team member before the changes can move to production

### Access Procedures
  * Access requests must be approved by the CFO
  * When an employee no longer has a valid email address, they no longer have access to Compass
  * When one employee replaces another, the second employees access is transferred to the first, after approval by the CFO.

See [Operations of Compass, FailOver and failure handling](Operations-of-Compass,-Failover-and-failure-handling)