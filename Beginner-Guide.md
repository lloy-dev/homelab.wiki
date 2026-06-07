An easy way to start your HomeLab Arc using Docker + Tailscale.

## Tailscale Account Creation

Tailscale will allow you to access your machines/servers remotely without exposing it to the public internet.

1. Create an account at https://login.tailscale.com/start. Sign up with any of your preferred provider.
2. Download and install Tailscale client on your device. There should be a guide at the bottom of the page like this.
    > For Linux, install from the terminal\
    > For MacOS, you can download from the App store.\
    > For Windows, there should be a link to the `.exe` file in the guide.

    <img width="100%" alt="Device setup guide" src="https://github.com/user-attachments/assets/5775e904-0849-4fe0-98a1-77881dbab31a" />

3. Open the Tailscale client you just installed (depending on your OS there should an icon in your taskbar with the Tailscale logo) and login with your account then choose to connect.

    <img width="236" height="299" alt="Screenshot 2026-05-29 at 9 55 51 PM" src="https://github.com/user-attachments/assets/15384156-5e27-46d1-afae-4241d49f9bba" />

4. Back to your Tailscale admin. You may need to approve your device before it can successfully connect to your Tailnet (Tailscale Network).

    <img width="100%" alt="Machine approval preview" src="https://github.com/user-attachments/assets/5408b5bb-a4e4-465e-961e-ea36b39bc3a2" />

5. go to Access controls and create a Tag to be used later.

    <img width="100%" alt="Access control guide" src="https://github.com/user-attachments/assets/3a64026e-5e8e-44fb-a0ca-549694c584f2" />

6. Set a name for that Tag. I'll set mine to `homelab-test` for this guide.

    <img width="100%" alt="Tag creation guide" src="https://github.com/user-attachments/assets/ab9e32ed-f583-4662-8de9-51dd15067200" />

7. Save tag. This Tag will be necessary later.

## Docker Setup

You can use [Docker Desktop](https://docs.docker.com/desktop/) for Mac/Windows. For Linux, I recommend only installing Docker Engine and Docker Compose for a minimal setup.

## Simple Vaultwarden Guide

Vaultwarden is an alternative implementation of Bitwarden (a password manager). It is compatible with the official Bitwarden clients. We will use Vaultwarden server instead of the official Bitwarden server for self-hosting since it is a lot more lightweight.

Official Repository of Vaultwarden: https://github.com/dani-garcia/vaultwarden

1. Setup a folder/directory in your somewhere in your machine where we will be working on.
2. Create a `docker-compose.yml` file in that directory. This is the [minimal compose file](https://github.com/dani-garcia/vaultwarden#docker-compose).
    ```yml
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
4. Open a browser and enter http://127.0.0.1:8000. If the login page appears, you now have a running Vaultwarden server but if you try to create an account, you will get an error that a secure URL is required. We will fix that with Tailscale.
5. Back to the Terminal and enter `docker compose down` to stop and remove the containers.

### Vaultwarden with Tailscale

The initial steps above will only get us Vaultwarden running locally. Now we'll add Tailscale as a sidecar to make it available within the Tailnet and secure it with https.

1. Make some updates in the `docker-compose.yml` file.
    - Add the Tailscale sidecar called `vaultwarden-tailscale`.
    - Remove `ports` from `vaultwarden`. We won't need to expose the ports here anymore
    - Add `network_mode: "service:vaultwarden-tailscale"` in `vaultwarden`. This will make vaultwarden share the same network as Tailscale.

```yml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    network_mode: "service:vaultwarden-tailscale"
    restart: unless-stopped
    environment:
      DOMAIN: "https://vw.domain.tld" # we will update this next
    volumes:
      - ./vw-data/:/data/

  vaultwarden-tailscale:
    image: tailscale/tailscale:latest
    container_name: vaultwarden_tailscale
    hostname: vaultwarden-test
    cap_add:
      - NET_ADMIN
      - NET_RAW
    environment:
      - TS_AUTHKEY=tskey-client-notAReal-OAuthClientSecret1Atawk # we will update this next
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_USERSPACE=false
      - TS_SERVE_CONFIG=/config/tailscale.json
    volumes:
      - ./ts-data:/var/lib/tailscale
      - ./config:/config
    devices:
      - /dev/net/tun:/dev/net/tun
    restart: unless-stopped
```
2. Find your [Tailnet DNS name](https://login.tailscale.com/admin/dns). I will be referring this as `xxx.ts.net`.

    <img width="792" height="545" alt="image" src="https://github.com/user-attachments/assets/24b05642-3f0b-42d9-887d-11f42d83ed73" />

3. Back to your `docker-compose.yml` file, update the `DOMAIN` environment of `vaultwarden`. `vaultwarden-test` came from the `hostname` of `vaultwarden-tailscale` (docker compose file). Make sure to replace the `xxx`.
    ```yml
    environment:
      DOMAIN: "https://vaultwarden-test.xxx.ts.net"
    ```
4. Back to your [Tailscale Admin under Settings > Keys](https://login.tailscale.com/admin/settings/keys), click on Generate auth key. Fill up Description, set any Expiration and make sure to add a Tag (the one we created earlier `homelab-test`).

    <img width="546" alt="Generate auth key preview" src="https://github.com/user-attachments/assets/0fcad44f-6c74-48bb-8f2a-f8fd47ca8a43" />

5. Click on generate key and make sure to copy the generated key as it will only show once. If you have not copied it, feel free to revoke it and generate a new one.
6. Back to your `docker-compose.yml` file, update the `TS_AUTHKEY` environment of `vaultwarden-tailscale` using the key you generated earlier.
    ```yml
    environment:
      - TS_AUTHKEY=tskey-auth-here
    ```
7. One more thing you'll need is a config file. If you remember from step 1, we removed the `ports` so we'll need a config file to reverse proxy the ports in Tailscale making it accessible through https://vaultwarden-test.xxx.ts.net.
8. Create a config folder and a `tailscale.json` file inside that folder. Add the following in that file.
```json
{
  "TCP": {
    "443": {
      "HTTPS": true
    }
  },
  "Web": {
    "${TS_CERT_DOMAIN}:443": {
      "Handlers": {
        "/": {
          "Proxy": "http://127.0.0.1:80"
        }
      }
    }
  },
  "AllowFunnel": {
    "${TS_CERT_DOMAIN}:443": false
  }
}
```
9. Your final setup should now look like this.

<img width="100%" alt="Final setup preview" src="https://github.com/user-attachments/assets/eca98da5-9ce6-4f19-bd93-8414a13b1126" />

10. Open a terminal and enter `docker compose up -d`.
11. After the containers has successfully started, we'll need to approve the device in your Tailscale Admin.

    <img width="100%" alt="Machine approval preview" src="https://github.com/user-attachments/assets/777a10ca-68d8-4423-8e46-ced9be98f949" />

12. After approval, try accessing https://vaultwarden-test.xxx.ts.net and creating an account. You can use any e-mail even if it does not exist. This will not send out any actual e-mail as you'll need to setup SMTP for that.

### Using the Official Bitwarden Client Apps

1. Download one of [Bitwarden's official client apps](https://bitwarden.com/download/). I'll be using the Bitwarden Firefox extension for this guide. This is pretty much similar to any device you want to use. You can even use your mobile device. Just make sure your devices are connected to the same Tailnet and make sure the Vaultwarden container we setup earlier is up and running.
2. Open the Bitwarden app and select the "self-hosted" option.

    <img width="471" alt="Bitwarden Extension start" src="https://github.com/user-attachments/assets/5a6cdd9f-6663-47fd-8e0f-62b566ddfa8b" />

3. Enter your Vaultwarden domain as the server URL (the one with https://vaultwarden-test.xxx.ts.net).

    <img width="473" alt="Connect to Vaultwarden server" src="https://github.com/user-attachments/assets/8beae683-4239-46bc-a4ca-ad1b6fefbf24" />

4. Click on save and you should be able to login with the accounts you created in your Vaultwarden server.

## Want More?

There's a nice [list of applications](https://github.com/awesome-selfhosted/awesome-selfhosted) you can self-host. Most likely you can just pair them with a Tailscale sidecar and it should work. You can also check out a few samples I went through in the [support/v1 branch](https://github.com/lloy-dev/homelab/tree/support/v1). I recommend trying out Jellyfin and Immich as they are also one of my most used applications. Have fun experimenting~