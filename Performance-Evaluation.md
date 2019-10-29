## Performance Evaluation
Sometimes mistakes creep into the functions and lookups used in the migration (not errors, but functional mistakes, like not using an index in a query).  You can easily tell where all the time is spent in the JSON creation by looking the introspection tables.

~~~~
SELECT *
  FROM pre_etl_introspection t
 WHERE t.monitored_step LIKE '%Migrate Employees%'  
     /* The monitored step starts with the Migration Group Name
        See group_name in select * from PRE_ETL_MIGRATION_GROUPS t 
     */
 ORDER BY t.monitored_context
~~~~
Look out especially for : execute dynamic select in the MONITORED_ASPECT : you will see minimum, maximum and average times.  This tells you the amount of SQL execution time.

There are lots of other interesting bits of information in this result that will help you tune your migration.

See : https://github.com/finos/exodus/wiki/Useful-Queries#predict-the-step-run-time