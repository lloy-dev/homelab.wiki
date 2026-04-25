# HomeLab

Welcome to the homelab wiki!

## Backup

- Using a bash script to backup a folder. Please see [scripts folder](../scripts).
- Backup a docker volume
  ```bash
  docker run --rm -v <volume_name>:/data -v $(pwd):/backup alpine tar czf /backup/<backup_volume_name>.tar.gz -C /data .
  ```
  e.g.
  ```bash
  docker run --rm -v penpot_db:/data -v $(pwd):/backup alpine tar czf /backup/penpot_db.tar.gz -C /data .
  ```