
```java
psql -U <User> postgres -h 104.196.175.120
```

Download table to current client location
```java
postgres=> \copy <table_name> TO '<file_name>.csv' DELIMITER ',' CSV HEADER;
```