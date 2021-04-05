Based on [https://stackoverflow.com/a/57977846/2013924](https://stackoverflow.com/a/57977846/2013924)

`docker exec -i container_name pg_restore -U postgres_user -v -d database_name < /dir_backup_outside_container/file_name.tar`
