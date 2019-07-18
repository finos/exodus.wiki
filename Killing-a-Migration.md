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