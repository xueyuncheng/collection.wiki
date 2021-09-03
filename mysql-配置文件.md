### mysql 的 docker-compose.yaml 文件

```yaml
version: '3.1'

services:

  db:
    image: mysql
    command: --default-authentication-plugin=mysql_native_password
    ports:
      - "3306:3306"
    volumes:
      - "./mysql:/var/lib/mysql"
      - "./mysql_conf/my.cnf:/etc/mysql/my.cnf"
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: XXXXXX
```


### my.cnf

```ini
[mysqld]
pid-file        = /var/run/mysqld/mysqld.pid
socket          = /var/run/mysqld/mysqld.sock
datadir         = /var/lib/mysql
secure-file-priv= NULL

# Custom config should go here
!includedir /etc/mysql/conf.d/

sql_mode = STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
slow_query_log=1
slow_query_log_file=/var/lib/mysql/slow-log.log
long_query_time=3
log_output=FILE,TABLE


```

### 慢查询相关的语句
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