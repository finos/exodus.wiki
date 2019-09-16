## Useful scripts
After making changes to the migration metadata you will almost certainly want to keep those changes safe.  One way to do this is to export the metadata and check the dump into a version control system.  See the below attached scripts.  EXPORT makes a dump and IMPORT is used to restore a dump.  Note that you should be very careful not to restore data over someone elses changes.

IMPORTANT : You should make regular exports and include them with your check-in to the Git Repo.

ONLY use the import onto a machine if you know it will not affect anyone else.

Its probably always safe to import on to the production database since NO ONE should be editing directly against Prod.  
~~~~
From the commands directory
export_etl_owner.cmd
import_etl_owner.cmd
~~~~