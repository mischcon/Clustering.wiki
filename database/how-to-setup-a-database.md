## 1.  Install MariaDB Server
* [MariaDB 10.1 Series](https://downloads.mariadb.org/mariadb/10.1.22/) or 
* [later release](https://downloads.mariadb.org/)

## 2. Create ```db.conf``` file in ```../src/resources``` directory
* You'll find an example file at ```../src/resources/db.conf.example```
* Or just copy following code:

```conf
db {
  url      = "jdbc:mysql://localhost:3306/clustering?zeroDateTimeBehavior=convertToNull"
  driver   = "com.mysql.jdbc.Driver"
  username = "..."
  password = "..."
}
```
:exclamation: Check your `host`, `port` and `database name`