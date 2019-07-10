## Launching a Migration
**ONLY ONE MIGRATION CAN RUN AT A TIME**.  The system will prevent you from running more than one simultaneously.  This is to do with how the migration framework shares state across multiple threads.

Normally migrations run asynchronously, in other words the launch immediately returns control to the user.  You can track the progress of your migration using the log SQL (shown later).

Sometimes you might want the control to ONLY return once the migration has completed (or crashed).  

For example to run asynchronously:-
~~~~
BEGIN
   migration_run_framework.launch(i_batch                        => 1
                                 ,i_migration_group              => 'DEMO'
                                 ,i_context                      => 'DEMO'
                                 ,i_start_at_step                => 1
                                 ,i_concurrency                  => 8
                                 ,i_max_rows_per_thread          => 500
                                 ,i_suppress_emails_bool         => TRUE
                                 ,i_halt_on_error_bool           => TRUE
                                 ,i_master_monitors_monitor_bool => TRUE
                                 ,i_external_context_controller  => 'TRUNC_TARGET=TRUE;JOB=SALESMAN');
END;
~~~~

If you want to run a migration and also WAIT for it to complete then you will need to do something like the following:

~~~~
BEGIN
   migration_run_framework.launch(i_batch                        => 1
                                 ,i_migration_group              => 'DEMO'
                                 ,i_context                      => 'DEMO'
                                 ,i_start_at_step                => 1
                                 ,i_concurrency                  => 8
                                 ,i_max_rows_per_thread          => 500
                                 ,i_suppress_emails_bool         => TRUE
                                 ,i_halt_on_error_bool           => TRUE
                                 ,i_master_monitors_monitor_bool => TRUE
                                 ,i_external_context_controller  => '');
   --
   WHILE nvl(pkg_pre_etl_tools.fn_get_context_value(i_attr => 'MGCTX_MIGRATION_RUNNING')
            ,'FALSE') = 'TRUE'
   LOOP
         dbms_lock.sleep(seconds => 5);
   END LOOP;
END;
~~~~

## Post Migration Status Check
If you have just run your migration, and you have waited until it completed (for example as above with a wait, or you have been patiently watching the log), 

You can programmatically check if the migration succeeded.

~~~~
BEGIN
   /*------------------------------------------------------------------------------------
   ** Returns the exit status of the migration
   ** SUCCESS / FAILED / KILLED / UNKNOWN
   **
   ** UNKNOWN means a migration hasn't just been run or was run before we had a way of 
   ** capturing the exit status.
   */

   IF migration_run_framework.fn_get_exit_status IN
      ('KILLED', 'FAILED')
   THEN
      raise_application_error(-20000
                             ,'Migration ended with status : ' ||
                              migration_run_framework.fn_get_exit_status);
   END IF;
END;
~~~~


## Performance Evaluation
Sometimes mistakes creep into the functions and lookups used in the migration (not errors, but functional mistakes, like not using an index in a query).  You can easily tell where all the time is spent in the JSON creation by looking the introspection tables.

~~~~
SELECT *
  FROM pre_etl_introspection t
 WHERE t.monitored_step LIKE 'ENTITIES-7%'  /* The monitored step starts with the Migration Group Name : See group_name in select * from PRE_ETL_MIGRATION_GROUPS t */
 ORDER BY t.monitored_context
~~~~
Look out especially for : execute dynamic select in the MONITORED_ASPECT : you will see minimum, maximum and average times.  This tells you the amount of SQL execution time.

There are lots of other interesting bits of information in this result that will help you tune your migration.



## Killing a Migration
If you have launched your migration by mistake, or the migration framework is reporting that a migration IS RUNNING but you have confirmed that there is definitely no migration running, then you can kill the migration by using the following.

example:-
~~~~
BEGIN
   migration_run_framework.kill_launcher(i_killer            => USER
                                        ,i_skip_monitor_bool => FALSE);
END;
/
~~~~

## Handling Migration Failure
A common requirement might be to recover the target to the original state that existed BEFORE the migration had begun.  You can achieve this by defining an external context ( i_external_context_controller  param ), and combining that with the i_exception_group param.  Then you should define an early +Process step to do something like the following (I have used an external controller called BACKUP_EXISTING_TARGET_DATA) - I then go on to set up another context called MIG_BACKUP_COMPLETED.

The MIG_BACKUP_COMPLETED context will be useful to know if the backup had originally succeeded.

This pattern is very useful if your migration can take a long time (for example overnight) - your organisation may have a need to have at least some functional data available (even if its not the most recently migrated data) - so you might want to automatically recover the last known "good data" so you do not hold up other work that needs to occur on that database.



**Step 1:** Set up an early +Process to capture the original schema tables (IMPORTANT NOTE : ONLY THE TABLES DEFINED AS (Table Document) in the exodus tool will be backed up. NOT ALL TABLES in the target schema - if you want ALL tables then they will ALL need to be included into the (Table Document) type tables in the Exodus Tool)

~~~~
BEGIN
   IF pkg_pre_etl_tools.fn_get_context_value(i_attr => 'BACKUP_EXISTING_TARGET_DATA') = 'TRUE' THEN
     user_backup_restore_steps.pr_backup_schema(i_schema_name    => '${MCP_TS_OWNER}'
                                               ,i_context        => '${RUN_CONTEXT}'
                                               ,i_overwrite_bool => FALSE);

     user_backup_restore_steps.pr_backup_schema(i_schema_name    => '${MCP_RS_OWNER}'
                                               ,i_context        => '${RUN_CONTEXT}'
                                               ,i_overwrite_bool => FALSE);

     -- We need to know if the backup completed in case we need to run restore.
     -- We DON'T want to run the restore if the backup didn't complete.
     pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_BACKUP_COMPLETED'
                                     ,i_value => 'Y');
  END IF;
END;
~~~~

**Step 2:** Create a Migration +Process step late in the migration (As the very last step or after the main body of the migration).  This will clean up any backups because they can take up quite a bit of space,

~~~~
DECLARE
   l_backup_status VARCHAR2(1) := nvl(pkg_pre_etl_tools.fn_get_context_value
                                        (i_attr => 'MIG_BACKUP_COMPLETED'
                                        ,i_fail_if_no_run_context_yn => 'Y')
                                     ,'N');
BEGIN
   IF l_backup_status = 'Y'
   THEN
      -- Set to cleanup mode (we don't want to fail here and recover after all our hard work.
      pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_BACKUP_COMPLETED'
                                      ,i_value => 'C');
      user_backup_restore_steps.pr_remove_backups(i_schema_name => '${MCP_TS_OWNER}');
      user_backup_restore_steps.pr_remove_backups(i_schema_name => '${MCP_RS_OWNER}');
      --
      migration_run_framework.pr_log(i_log_type  => migration_run_framework.fn_info
                                    ,i_log_entry => 'BACKUPS OF ORIGINAL TARGET DATA CLEANED UP'
                                    ,i_log_batch => :batch);
   END IF;
END;
~~~~

**Step 3:** Create a Migration Group (this needs to be done manually (once) - you may need to use the R button (refresh button in the main window) to see this if the Exodus interface is already running).

~~~~
INSERT INTO pre_etl_migration_groups
   (group_name
   ,group_title
   ,group_description
   ,display_order)
VALUES
   ('EXCEPTION GROUP'
   ,'Exception Group'
   ,'Exception Group To Run In The Event Of Unexpected Failure'
   ,900)
/


COMMIT
/
~~~~

Step 4:

In the NEW EXCEPTION GROUP (that was created in Step 3)

Create a RESTORE TARGETS (+Process Step) similar to the following:

~~~~
DECLARE 
   l_backup_status VARCHAR2(1)
                   := nvl(pkg_pre_etl_tools.fn_get_context_value(i_attr => 'MIG_BACKUP_COMPLETED'
                                                                ,i_fail_if_no_run_context_yn => 'Y')
                          ,'N');
BEGIN
   IF l_backup_status = 'Y'
   THEN
      user_backup_restore_steps.pr_restore_schema(i_schema_name => '${MCP_TS_OWNER}'
                                                 ,i_context     => '${RUN_CONTEXT}');
      user_backup_restore_steps.pr_restore_schema(i_schema_name => '${MCP_RS_OWNER}'
                                                 ,i_context     => '${RUN_CONTEXT}');
      COMMIT;
      -- If we have successfully restored we can get rid of the backups.
      user_backup_restore_steps.pr_remove_backups(i_schema_name => '${MCP_TS_OWNER}');
      user_backup_restore_steps.pr_remove_backups(i_schema_name => '${MCP_RS_OWNER}');
      --
      migration_run_framework.pr_log(i_log_type  => migration_run_framework.fn_info
                                    ,i_log_entry => 'ORIGINAL TARGET DATA RESTORED'
                                    ,i_log_batch => :batch);
   ELSIF l_backup_status = 'C' THEN
      migration_run_framework.pr_log(i_log_type  => migration_run_framework.fn_warning
                                    ,i_log_entry => 'DID NOT RESTORE BECAUSE BACKUP WAS CLEANED UP'
                                    ,i_log_batch => :batch);
   ELSE
      migration_run_framework.pr_log(i_log_type  => migration_run_framework.fn_warning
                                    ,i_log_entry => 'DID NOT RESTORE BECAUSE BACKUP DID NOT HAPPEN.'
                                    ,i_log_batch => :batch);
   END IF;
END;
~~~~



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

## Getting a report of the mappings.
Its useful to take regular reports of mappings in case as mistake is made and a mapping and its associated function/ lookups etc become damaged.

You should spool the output somewhere and keep it for later lookup.

Use the script in <exodus home>\migration\scripts\mapping_reports\mapping_report.sql



## Launching jobs from within the run steps
If you need to launch a job from within a run-step use the call :-

~~~~
migration_run_framework.pr_start_managed_job(i_job_name => 'RESET_TDTM32_XML_MSG'
                                            ,i_job_sql  => 'BEGIN your_code_here END;')
~~~~

That way the migration framework will "KNOW" about your launched job so that it can be stopped and managed correctly through the framework.

If you want to use DBMS_PARALLEL_EXECUTE to have some parallel activity that you have specifically crafted then please use the following 2 calls to notify the run framework.

~~~~
migration_run_framework.pr_register_parallel_task
migration_run_framework.pr_deregister_parallel_task
~~~~

For example
~~~~
migration_run_framework.pr_register_parallel_task(i_task_name => 'MY_HAND_CRAFTED_PARALLEL_JOB');
 
              dbms_parallel_execute.create_chunks_by_number_col(task_name    => 'MY_HAND_CRAFTED_PARALLEL_JOB'
                                                               ,table_owner  => 'XYZ_SCHEMA'
                                                               ,table_name   => 'MY_TABLE'
                                                               ,table_column => 'ID'
                                                               ,chunk_size   => 100000);
              dbms_parallel_execute.run_task(task_name      => 'MY_HAND_CRAFTED_PARALLEL_JOB'
                                            ,sql_stmt       => l_sql_clob
                                            ,language_flag  => dbms_sql.native
                                            ,parallel_level => l_threads);
 
migration_run_framework.pr_deregister_parallel_task(i_task_name => 'MY_HAND_CRAFTED_PARALLEL_JOB');
~~~~