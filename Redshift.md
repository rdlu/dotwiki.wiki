# Date Cycles Table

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