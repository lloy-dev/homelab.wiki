## Pi-hole

### Setting a password

Enter docker container
```bash
docker exec -it pihole_server sh
```

Set a password
```bash
pihole setpassword
```

### Recommended Block List

- https://github.com/hagezi/dns-blocklists

## Vaultwarden

### Securing Admin Token

Make sure the docker container is running and enter the command below.
```bash
docker exec -it vaultwarden_server /vaultwarden hash
```
Enter a strong password you want to use for Admin login. A hash will be generated then put the generated string in the `.env` or replace the value from the web app.