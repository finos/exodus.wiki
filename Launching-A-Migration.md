## Launching a Migration
**ONLY ONE MIGRATION CAN RUN AT A TIME**.  The system will prevent you from running more than one simultaneously.  This is to do with how the migration framework shares state across multiple threads.

Normally migrations run asynchronously, in other words they launch & then immediately return control to the user.  You can track the progress of your migration using the log SQL (shown later).

**NOTE : You do not need the GUI to run the migration.**  You can develop the metadata using the GUI and then transport the metadata to your target run platform which might be on a managed db (for example AWS).

Sometimes you might want the control to ONLY return once the migration has completed (or crashed), in other cases you might want to launch the migration and then continue (Asynchronous Operation).  


To run **Asynchronously**:-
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

***NOTICE THE i_external_context_controller VALUES !***
You can pass parameters INTO your migration and access them to set up JSON attributes, or as values for Query Predicates.
To access the above parameters passed in like this use:
~~~~
pkg_pre_etl_tools.fn_get_context_value(i_attr => 'JOB')
or
pkg_pre_etl_tools.fn_get_context_value(i_attr => 'TRUNC_TARGET')
~~~~
Values are returned as VARCHAR2.  There is an optional parameter to **fn_get_context_value** that can be used to throw an error if the context value is not found.

There is video example of this [Using contexts in a migration,](https://youtu.be/G_q1Kqqx6LQ?t=194).

If you want to run a migration and also WAIT for it to complete then you will need to do something like the following.

To run **Synchronously**:-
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
     AND nvl(pkg_pre_etl_tools.fn_get_context_value(i_attr => 'MGCTX_EXIT_STATE')
            ,'NOT_FAILED') != 'FAILED'
   LOOP
      dbms_lock.sleep(seconds => 5);
   END LOOP;
   --
   IF pkg_pre_etl_tools.fn_get_context_value(i_attr => migration_run_framework.fn_ctx_exit_state) !=
      'SUCCESS'
   THEN
      raise_application_error(-20000, 'Failure detected.');
   END IF;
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
