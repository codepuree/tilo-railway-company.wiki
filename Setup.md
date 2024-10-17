## Setup Script as a Service

Script(s) [setup as Service](https://tecadmin.net/setup-autorun-python-script-using-systemd/) with automatic (re)start
- Create Systemd service file
- Enable and Start service
> - `sudo systemctl daemon-reload`
> - `sudo systemctl enable powerPi.service`
> - `sudo systemctl start powerPi.service`
- Check state
> - `sudo systemctl status powerPi.service`

![Screenshot 2024-10-17 081110](https://github.com/user-attachments/assets/f0df5492-70ae-46e8-84ad-581a71d2d41f)
