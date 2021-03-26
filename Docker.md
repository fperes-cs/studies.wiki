NAT:
```
-p host:container
-P assign random port to host
```

Use host network directly:
```
--network host
```

Storage:
```
-v host_dir:container_dir
```

Example:
```
docker run --network host -d -v ~/dockerdata/mysql:/var/lib/mysql -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql
```