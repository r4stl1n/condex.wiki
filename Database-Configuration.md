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

3. Fill out the mysql-related fields in the CondexConfig.py file
* MYSQL_DB_NAME
* MYSQL_DB_USER
* MYSQL_USER_PASSWORD
* MYSQL_HOST

4. Change the USE_DATABASE field in the config file to MYSQL

### Postgres Setup

1. Create a database called 'condex'

> pqsql> create database condex;

3. Fill out the postgres-related fields in the CondexConfig.py file
* POSTGRES_DB_NAME
* POSTGRES_DB_USER
* POSTGRES_USER_PASSWORD
* POSTGRES_HOST

4. Change the USE_DATABASE field in the config file to POSTGRES