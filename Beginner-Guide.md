# Beginner Guide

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
