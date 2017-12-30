## Database Configuration

By default condex utilizes sqlite3 to store and manage its database. However for production setups it is recommended to utilize Mysql or Postgres to avoid the database being locked issue that can occur when the read write speed of the file on disk is lack luster.


### Assumptions
For these instructions we are going to assume you have already install the required database software for your operating system.

### Mysql Setup

Note: It is expected that you use the mysqlclient pip library rather than the pymysql due to native execution speed. To install it please run
> pip install mysqlclient

Note: If this command fails with 'mysql_config not found' you may need to install the mysql dev client:
> apt-get install libmysqlclient-dev

Instructions:

1. Create a database called 'condex'

> sql> create database condex;

2. Assign a user called 'condex'@'localhost' permissions to the database
> sql> grant all on condex.* to 'condex'@'localhost' identified by 'your_password_here'

3. Open the database.py file located in the Config/ directory and comment out the following line by putting a # infront of it.

> #internal_database = PooledSqliteDatabase(CondexConfig.DATABASE)

4. Uncomment and fill out the following block by remove the # infront of the lines and replacing the username, password, host, and database name.

> internal_database = PooledMySQLDatabase(
    'condex',
    user='condex',
    passwd='your_password_here',
    host='localhost',
    max_connections=32,
    stale_timeout=300,
)


### Postgres Setup

1. Create a database called 'condex'

> pqsql> create database condex;

2. Open the database.py file located in the Config/ directory and comment out the following line by putting a # infront of it.

> #internal_database = PooledSqliteDatabase(CondexConfig.DATABASE)

3. Uncomment and fill out the following block by remove the # infront of the lines and replacing the username, password, host, and database name.

> internal_database = PooledPostgresqlDatabase(
    'database_name',
    user='database_user',
    password='database_password',
    host='database_host',
    max_connections=32,
   stale_timeout=300,
)