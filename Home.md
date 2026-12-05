# HomeLab

Welcome to the homelab wiki!

## User Setup

1. Create a user per service/container.
    ```bash
    sudo useradd --system --no-create-home -s /bin/false docker-servicename
    ```
2. Check `uid` and `gid`.
    ```bash
    id docker-servicename
    ```
3. Set in your `.env` or compose file.
    ```yaml
    services:
      something:
        # ...
        user: ${PUID}:${PGID}
    ```
4. Set permissions to necessary directory/files.
    ```bash
    sudo chown -R docker-servicename:docker-servicename path/
    ```

    ```bash
    sudo chmod -R 640 path/
    ```

## Backup

- Using a bash script to backup a folder. Please see [scripts folder](../).
- Backup a docker volume.
  ```bash
  docker run --rm -v <volume_name>:/data -v $(pwd):/backup alpine tar czf /backup/<backup_volume_name>.tar.gz -C /data .
  ```
  e.g.
  ```bash
  docker run --rm -v penpot_db:/data -v $(pwd):/backup alpine tar czf /backup/penpot_db.tar.gz -C /data .
  ```