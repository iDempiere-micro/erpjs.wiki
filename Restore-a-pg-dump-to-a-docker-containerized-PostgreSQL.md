Based on [https://stackoverflow.com/a/57977846/2013924](https://stackoverflow.com/a/57977846/2013924)

`docker exec -i container_name pg_restore -U postgres_user -v -d database_name < /dir_backup_outside_container/file_name.tar`

e.g. `docker exec -i pg-docker pg_restore -U postgres -v -d gt2 < C:\Users\david\Downloads\backup\export`
