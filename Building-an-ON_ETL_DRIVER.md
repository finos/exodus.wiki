OED or ON ETL DRIVERS are useful to driving your migration and for providing a way to scale your migration by running multiple threads to make maximum use of your processing capabilities.

OEDs can be used to acquire computationally expensive values (in the UTILITY_FIELDS so that you can use them in your target JSON and Tables).  One major advantage of using OEDs is that it breaks down large DML into smaller transactions, these can be restarted at the point of failure (sub step) rather than rolling back the whole step and starting again.

If you decide to use the OED you must set the driving source table to use the driver.

Things to consider:-

* Using the UTILITY_FIELDs to hold rowids that you can select against in the JSON.
* Making maximum use of the limited number of UTILITY_FIELDS by using the UTILITY_FIELDS to hold multiple values (either by using a defined separator, or as miniature JSON documents that you can extract values from.
* You can also insert (with a multi-table insert) into a companion table so that you can join this as necessary in your migration.

~~~~
DECLARE
   l_schema            VARCHAR2(30) := '${STG_ETL_OWNER}';
   l_table             VARCHAR2(30) := upper( '<YOUR SOURCE TABLE TO BUILD DRIVER FROM>' );
   l_rows_per_thread   PLS_INTEGER := to_number(pkg_pre_etl_tools.fn_get_context_value(i_attr => migration_run_framework.fn_ctx_rows_per_thread));
   l_partitions_in_set NUMBER;
BEGIN
   --
   EXECUTE IMMEDIATE 'TRUNCATE TABLE ON_ETL_DRIVER';
   --
   INSERT /*+append */
   INTO on_etl_driver
      (source_schema
      ,source_table_name
      ,grouping_code
      ,order_within_grouping
      ,partitions_in_set
      ,staged_rowid
      ,utility_field_1
      ,utility_field_2
      ,utility_field_3
      ,utility_field_4
      ,utility_field_5)
   SELECT /*+parallel ( ${parallelism} ) */
       l_schema
      ,l_table
      ,<SOME COLUMN TO GROUP BY>
      ,rownum
      ,greatest(round(COUNT(*) over() / l_rows_per_thread) - 1, 0)
      ,drv.rowid
      ,NULL                    AS UT_1
      ,NULL                    AS UT_2
      ,NULL                    AS UT_3
      ,NULL                    AS UT_4
      ,NULL                    AS UT_5
        FROM ${stg_etl_owner}.<YOUR SOURCE TABLE TO BUILD DRIVER FROM> drv
       WHERE drv.migration_batch_id = :batch
         AND drv.migration_status IS NULL;
   --
   COMMIT;
END;
~~~~