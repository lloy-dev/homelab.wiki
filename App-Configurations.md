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

## Vaultwarden

### Securing Admin Token

Enter while docker container is running
```bash
docker exec -it vaultwarden_server /vaultwarden hash
```
Then put the generated string in the `.env` or replace the value from the web app.