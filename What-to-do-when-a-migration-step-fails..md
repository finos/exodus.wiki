# What to do when a migration step fails.

There is a decision path to be followed and there are technicalities that need to be handled.

* Is the step that has failed a +Process type step or a +Migration type step?

### +Process Step
If it’s a +Process Step, you will need to look inside that process and decide how it has handled its part of the migration.  
Some +Process steps can be very complicated, they may even launch their own jobs (although if they do this then they should definitely use the `migration_run_framework.pr_start_managed_job` or the `migration_run_framework.pr_register_parallel_task` and `migration_run_framework.pr_deregister_parallel_task` tools to manage that).

**Bottom line**, you need to understand the transaction boundaries and progress accordingly.
HOWEVER, generally +Process steps are self-contained and either commit or rollback at their end.  In those circumstances, if that step fails, you know that you can probably simply restart from the failed STEP once you have dealt with any impediment.

For example to restart from a specific step : -
~~~
BEGIN
   migration_run_framework.launch(i_batch                        => 232
                                 ,i_migration_group              => 'MIG_GROUP_ABC'
                                 ,i_context                      => 'PROD'
                                 ,i_start_at_step                => 10
                                 ,i_concurrency                  => 8
                                 ,i_max_rows_per_thread          => 500
                                 ,i_suppress_emails_bool         => TRUE
                                 ,i_halt_on_error_bool           => TRUE
                                 ,i_master_monitors_monitor_bool => TRUE
                                 ,i_external_context_controller  => '');
END;
~~~

Note that you may also run any step you like BEFORE the migration starts at step 10 (in the above example you might want to set up some global contexts and run some other rerunnable steps) ; use the `i_always_run_steps_comma_sep` parameter. For example `,i_always_run_steps_comma_sep => '1,3,5'`


### +Migration Step

If the failed step is a +Migration type Step you need to see if it was using an ON_ETL_DRIVER.
If the step is NOT using an ON_ETL_DRIVER then it is simple, it either completes successfully and is committed, or it rolls back.  Therefore you can simply restart the migration from the failed STEP once you have dealt with the impediment that is causing the failure.

### ON_ETL_DRIVER
If the step IS a +Migration Step that uses an ON_ETL_DRIVER then you need to know which threads failed.
Notice I use the plural “Threads” because more than 1 thread can fail.
Based on the `on_etl_log` snippet at the bottom of this article.
In the example below I can see that:-

* 8 Threads were started (0 through 7)
* Thread 7, and then thread 6 failed.
* Threads 2,4 and 5 completed (Tidied away)
* Threads 0,1 and 3 were killed

We can see that the reason for the migration failure occurred inside the creation of the JSON.  The very next error line is from the thread that failed and it does contain the name of the JSON that had the issue:  `(Stage 15) xyz JSON doc :` You can examine the extended log info to determine what exactly caused the migration to fail.
I can also see that some threads completed successfully.

I can see that this migration group was at step 15 : Migrate Table XYZ  (In this case I just happen to know that Migrate Table XYZ is step 15) – You can use the **Order numbers** in the EXODUS tool to find out the Step Number. ("Order" and "Step" are **synonymous**).
In this example we need to run threads 0,1,3,6 and 7 MANUALLY and the restart the migration from thread 8.

**NOTE ONLY CONTINUE IF YOU HAVE SOLVED THE ISSUE THAT HAS CAUSED THE MIGRATION TO FAIL.**

To run the threads manually you need to first setup the contexts as it would have been when the migration was running.

1)	Look at the first errored thread in the log and take the contents of the log_extended_info column.
It will look something like this…
~~~
BEGIN
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_CONCURRENCY' ,i_value => '8');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_FAULT_DETECTED' ,i_value => 'TRUE');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_FORCE_EMAIL' ,i_value => 'FALSE');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_JOB_CLASS' ,i_value => 'DEFAULT_JOB_CLASS');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_LOCK_HANDLE' ,i_value => '1073743200107374320089');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_MIGRATION_BATCH' ,i_value => '232');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_MIGRATION_GROUP' ,i_value => 'MIG_STEP_ABC');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_MIGRATION_RUNNING' ,i_value => 'TRUE');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_MIGRATION_START_TIME' ,i_value => '13-AUG-2019 17:32:45.380047');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_ROWS_PER_THREAD' ,i_value => '500');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_RUN_CONTEXT' ,i_value => 'PROD');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_START_AT_STEP' ,i_value => '1');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_STEP_NAME' ,i_value => '##FAILED##');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MGCTX_STOP_AT_STEP' ,i_value => '');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIGRATION_MONITOR_JOB_ALIVE' ,i_value => 'TRUE');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_0_20190813173305852703' ,i_value => 'STARTED');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_1_20190813173305874803' ,i_value => 'STARTED');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_3_20190813173305919352' ,i_value => 'STARTED');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_5_20190813173305960861' ,i_value => 'STARTED');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_6_20190813173305984073' ,i_value => 'STARTED');
   pkg_pre_etl_tools.pr_set_context(i_attr  => 'MIG_7_20190813173306004829' ,i_value => 'STARTED');
END;
~~~

2)	Run the code shown above in a PL/SQL develop(or whatever IDE you use).

3)	Run the threads that did not complete normally.
Run the failed threads 0,1,3,6 and 7 MANUALLY
EG. 
~~~
BEGIN
   mig_0_20190813173305852703;
   mig_1_20190813173305874803;
   mig_3_20190813173305919352;
   mig_6_20190813173305984073;
   mig_7_20190813173306004829;
END;
~~~

4)	Now KILL the migration – this clears all contexts and resets ready for relaunch.
~~~
BEGIN
   migration_run_framework.kill_launcher(i_killer            => 'My Name'
                                        ,i_skip_monitor_bool => FALSE);
END;
~~~

5)	Relaunch the migration from the next thread on the step that failed (Step 15) that would have run.  In our example that would be thread 8.
~~~
BEGIN
   migration_run_framework.launch(i_batch                        => 232
                                 ,i_migration_group              => 'MIG_GROUP_ABC'
                                 ,i_context                      => 'PROD'
                                 ,i_start_at_step                => 15
                                 ,i_start_at_thread              => 8
                                 ,i_concurrency                  => 8
                                 ,i_max_rows_per_thread          => 500
                                 ,i_suppress_emails_bool         => TRUE
                                 ,i_halt_on_error_bool           => TRUE
                                 ,i_master_monitors_monitor_bool => TRUE
                                 ,i_external_context_controller  => '');
END;
~~~

6)	Once your migration is FULLY complete you should clean up any mig_ procs that are lying around; For general housekeeping.


I like to show the log by :-

`select * from on_etl_log where log_id order by 1 desc`

In other words I like to view it in reverse order, with the most recent entry at the top.


|    <sup>LOG_ID    </sup>|    <sup>LOG_TYPE    </sup>| <sup>LOG_BATCH</sup> |  <sup>LOG_CONTEXT</sup> |    <sup>LOG_MIGRATION_GROUP</sup>    |    <sup>LOG_ACTIVITY_GROUP</sup>    |    <sup>LOG_ENTRY</sup>                                                                                                                                                                                         |    <sup>LOG_TS</sup>                       |
|-------------------------|---------------------------|----------------------|-------------------------|--------------------------------------|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|
|    <sup>63512     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##</sup>            |    <sup>Monitor Job Finished Successfully.                                                                                                                                                                </sup>|    <sup>13-AUG-19 17.33.18.568770    </sup>|
|    <sup>63511     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##</sup>            |    <sup>Jobs and threads Killed.                                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.18.564344    </sup>|
|    <sup>63510     </sup>|    <sup>WARNING     </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Monitor               </sup>|    <sup>      ORA-29278: SMTP transient error: 421 Service not available                                                                                                                                  </sup>|    <sup>13-AUG-19 17.33.18.564011    </sup>|
|    <sup>63509     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>EMAIL Generated for : DEV                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.18.557484    </sup>|
|    <sup>63508     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>TIDIED AWAY :   mig_5_20190813173305960861                                                                                                                                                        </sup>|    <sup>13-AUG-19 17.33.18.556502    </sup>|
|    <sup>63507     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Killed : MIG_TASK_3                                                                                                                                                                               </sup>|    <sup>13-AUG-19 17.33.18.541237    </sup>|
|    <sup>63506     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Killed : MIG_TASK_1                                                                                                                                                                               </sup>|    <sup>13-AUG-19 17.33.16.538079    </sup>|
|    <sup>63505     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Killed : MIG_TASK_0                                                                                                                                                                               </sup>|    <sup>13-AUG-19 17.33.14.535207    </sup>|
|    <sup>63504     </sup>|    <sup>ERROR       </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>ERROR IN :   mig_6_20190813173305984073 : ORA-20000: pkg_pre_etl_tools.fn_make_json :   (Stage 15) xyz JSON doc : Failed : ORA-20000: pkg_pre_etl_tools.fn_make_json   (2): json is not valid.    </sup>|    <sup>13-AUG-19 17.33.14.259902    </sup>|
|    <sup>63503     </sup>|    <sup>ERROR       </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Failed In fn_make_json.                                                                                                                                                                           </sup>|    <sup>13-AUG-19 17.33.14.238309    </sup>|
|    <sup>63502     </sup>|    <sup>INFO        </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Monitor - Killing launched jobs and threads.                                                                                                                                                      </sup>|    <sup>13-AUG-19 17.33.12.518781    </sup>|
|    <sup>63501     </sup>|    <sup>ERROR       </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>Master Job failed unexpectedly.                                                                                                                                                                   </sup>|    <sup>13-AUG-19 17.33.12.102548    </sup>|
|    <sup>63500     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>FAULT OR KILL DETECTED : No Further Child   Processes for : Migrate Table xyz - TASK# 15                                                                                                          </sup>|    <sup>13-AUG-19 17.33.12.100874    </sup>|
|    <sup>63499     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>TIDIED AWAY :   mig_4_20190813173305940269                                                                                                                                                        </sup>|    <sup>13-AUG-19 17.33.12.094093    </sup>|
|    <sup>63498     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>TIDIED AWAY :   mig_2_20190813173305895717                                                                                                                                                        </sup>|    <sup>13-AUG-19 17.33.12.079026    </sup>|
|    <sup>63497     </sup>|    <sup>ERROR       </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>##FAILED##            </sup>|    <sup>ERROR IN :   mig_7_20190813173306004829 : ORA-20000: pkg_pre_etl_tools.fn_make_json :   (Stage 15) xyz JSON doc : Failed : ORA-20000: pkg_pre_etl_tools.fn_make_json   (2): json is not valid.    </sup>|    <sup>13-AUG-19 17.33.11.905398    </sup>|
|    <sup>63496     </sup>|    <sup>ERROR       </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>Failed In fn_make_json.                                                                                                                                                                           </sup>|    <sup>13-AUG-19 17.33.11.892231    </sup>|
|    <sup>63495     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_7                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.06.022663    </sup>|
|    <sup>63494     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_7_20190813173306004829                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.06.019142    </sup>|
|    <sup>63493     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_6                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.06.000353    </sup>|
|    <sup>63492     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_6_20190813173305984073                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.05.997169    </sup>|
|    <sup>63491     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_5                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.979390    </sup>|
|    <sup>63490     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_5_20190813173305960861                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.05.976211    </sup>|
|    <sup>63489     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_4                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.956203    </sup>|
|    <sup>63488     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_4_20190813173305940269                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.05.953114    </sup>|
|    <sup>63487     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_3                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.935548    </sup>|
|    <sup>63486     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED : mig_3_20190813173305919352                                                                                                                                                            </sup>|    <sup>13-AUG-19 17.33.05.932382    </sup>|
|    <sup>63485     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_2                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.914467    </sup>|
|    <sup>63484     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_2_20190813173305895717                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.05.911262    </sup>|
|    <sup>63483     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_1                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.890984    </sup>|
|    <sup>63482     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED :   mig_1_20190813173305874803                                                                                                                                                          </sup>|    <sup>13-AUG-19 17.33.05.887976    </sup>|
|    <sup>63481     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>JOB LAUNCHED : MIG_TASK_0                                                                                                                                                                         </sup>|    <sup>13-AUG-19 17.33.05.870193    </sup>|
|    <sup>63480     </sup>|    <sup>STATUS      </sup>|    <sup>232    </sup>|    <sup>PROD      </sup>|    <sup>MIG_GROUP_ABC          </sup>|    <sup>Migrate Table XYZ     </sup>|    <sup>GENERATED : mig_0_20190813173305852703                                                                                                                                                            </sup>|    <sup>13-AUG-19 17.33.05.866940    </sup>|