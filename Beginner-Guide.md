An easy way to start your HomeLab Arc using Docker + Tailscale.

## Tailscale Account Creation

Tailscale will allow you to access your machines/servers remotely without exposing it to the public internet.

1. Create an account at https://login.tailscale.com/start. Sign up with any of your preferred provider.
2. Download and install Tailscale client on your device. There should be a guide at the bottom of the page like this.
    > For Linux, install from the terminal\
    > For MacOS, you can download from the App store.\
    > For Windows, there should be a link to the `.exe` file in the guide.\
    <img width="100%" alt="Device setup guide" src="https://github.com/user-attachments/assets/5775e904-0849-4fe0-98a1-77881dbab31a" />
3. Open the Tailscale client you just installed (depending on your OS there should an icon in your taskbar with the Tailscale logo) and login with your account then choose to connect.
4. Back to your Tailscale admin. You may need to approve your device before it can successfully connect to your Tailnet (Tailscale Network).
5. go to Access controls and create a Tag to be used later.
    <img width="100%" alt="Access control guide" src="https://github.com/user-attachments/assets/3a64026e-5e8e-44fb-a0ca-549694c584f2" />
6. Set a name for that Tag. I'll set mine to `homelab-test` for this guide.
    <img width="100%" alt="Tag creation guide" src="https://github.com/user-attachments/assets/ab9e32ed-f583-4662-8de9-51dd15067200" />
7. Save tag. This Tag will be necessary later.

## Docker Setup

You can use [Docker Desktop](https://docs.docker.com/desktop/) if you prefer having a GUI but you'll only need Docker Engine and Docker Compose for a minimal setup.

## Simple Vaultwarden Guide

Vaultwarden is an alternative implementation of Bitwarden (a password manager). It is compatible with the official Bitwarden clients. We will use Vaultwarden server instead of the official Bitwarden server for self-hosting since it is a lot more lightweight.

Official Repository of Vaultwarden: https://github.com/dani-garcia/vaultwarden

1. Setup a folder/directory in your somewhere in your machine where we will be working on.
2. Create a `docker-compose.yml` file in that directory. This is the [minimal compose file](https://github.com/dani-garcia/vaultwarden#docker-compose).
    ```
    services:
      vaultwarden:
        image: vaultwarden/server:latest
        container_name: vaultwarden
        restart: unless-stopped
        environment:
          DOMAIN: "https://vw.domain.tld"
        volumes:
          - ./vw-data/:/data/
        ports:
          - 127.0.0.1:8000:80
    ```
3. Open a terminal on that directory and try entering `docker compose up -d`. This will create and start the container as detached.
    <img width="100%" alt="image" src="https://github.com/user-attachments/assets/e861a1ee-4842-4453-a5ab-bc0810b7033f" />
    > If you notice the `vw-data` folder from the screenshot that is where all data is stored. It is automatically created once you start the docker container.
4. Open a browser and enter http://127.0.0.1:8000. If the login page appears, you now have a running Vaultwarden server.
5. Enter `docker compose down` to stop and remove the containers.

### Vaultwarden with Tailscale

The initial steps above will only get us Vaultwarden running locally. Now we'll add Tailscale as a sidecar to make it available within the Tailnet and make it more secure with https.

