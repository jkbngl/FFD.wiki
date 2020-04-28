# Export

## Export without Data
```
root@localhost:/# pg_dump -U postgres -s postgres > output.sql
```

##Export with Data:
```
root@localhost:/# pg_dumpall -U postgres -f output.sql
```


## Import

## Import with data:
```
psql -U postgres postgres > import.sql
```