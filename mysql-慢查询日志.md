```sql
select version();

show variables like '%slow_query_log%';

set global slow_query_log = 'ON';

select sleep(11);

show variables like '%slow%';
show variables like '%long_query_time%';

show variables like 'log_output';

set global log_output = 'FILE,TABLE';

select *, convert(sql_text using utf8) from mysql.slow_log;
```