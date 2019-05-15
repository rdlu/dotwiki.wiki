## Grant access forever to a group/user

    -- Create Read-Only Group     
    CREATE GROUP ro_group;

    -- Create User
    CREATE USER ro_user WITH password PASSWORD;

    -- Add User to Read-Only Group
    ALTER GROUP ro_group ADD USER ro_user;

    -- Grant Usage permission to Read-Only Group to specific Schema
    GRANT USAGE ON SCHEMA "ro_schema" TO GROUP ro_group;

    -- Grant Select permission to Read-Only Group to specific Schema
    GRANT SELECT ON ALL TABLES IN SCHEMA "ro_schema" TO GROUP ro_group;

    -- Alter Default Privileges to maintain the permissions on new tables
    ALTER DEFAULT PRIVILEGES IN SCHEMA "ro_schema" GRANT SELECT ON TABLES TO GROUP ro_group;

    -- Revoke CREATE privileges from group
    REVOKE CREATE ON SCHEMA "ro_schema" FROM GROUP ro_group;

## Testing sorting keys

    create table datasci.test_table_compound
    compound sortkey (created_at, id)
    as select * from public.test_table;

    create table datasci.test_table_interleaved
    interleaved sortkey (created_at, id)
    as select * from public.test_table;

This copy for me over a million rows tables works pretty fast (< 1 minute), so it's worthy to copy some optimized tables.

## Date Cycles Table

If you have some legacy queries using this: https://use-the-index-luke.com/blog/2011-07-30/mysql-row-generator

You can use the same in redshift (I have hundreds of queries), then later you can convert to generators and window functions at your pace.

    create or replace view public.month_cycles as
    select to_char(current_date - (generator_256.n || ' months')::interval, 'YYYY-MM-01') AS "MonthStart",
           to_char(last_day(current_date - (generator_256.n || ' months')::interval), 'YYYY-MM-DD') AS "MonthEnd",
           to_char(current_date - (generator_256.n || ' months')::interval, 'YYYYMM')::integer AS "Cycle"
    from public.generator_256 order by Cycle;


    CREATE OR REPLACE VIEW generator_16
    AS SELECT 0 n UNION ALL SELECT 1  UNION ALL SELECT 2  UNION ALL 
    SELECT 3   UNION ALL SELECT 4  UNION ALL SELECT 5  UNION ALL
    SELECT 6   UNION ALL SELECT 7  UNION ALL SELECT 8  UNION ALL
    SELECT 9   UNION ALL SELECT 10 UNION ALL SELECT 11 UNION ALL
    SELECT 12  UNION ALL SELECT 13 UNION ALL SELECT 14 UNION ALL 
    SELECT 15;


    CREATE OR REPLACE VIEW generator_256
    AS SELECT ( ( hi.n << 4 ) | lo.n ) AS n
     FROM generator_16 lo, generator_16 hi;

Yeah, this causes a lot of problems the same with generators. So don't use it. The most prosperous way to do that is to to use an external script to generate the data (I've used py+pandas to insert weekly and monthly data).


