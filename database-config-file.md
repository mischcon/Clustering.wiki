create ``db.conf`` file in ``../resources`` folder w/ following entry:
```
db {
  url      = "jdbc:mysql://localhost:3306/clustering?zeroDateTimeBehavior=convertToNull"
  driver   = "com.mysql.jdbc.Driver"
  username = " ... "
  password = " ... "
}
```

@michael.kamm @oliver.ziegert 