## Setup Script as a Service

Script(s) [setup as Service](https://tecadmin.net/setup-autorun-python-script-using-systemd/) with automatic (re)start
- Create Systemd service file
- Enable and Start service
> - `sudo systemctl daemon-reload`
> - `sudo systemctl enable powerPi.service`
> - `sudo systemctl start powerPi.service`
- Check state
> - `sudo systemctl status powerPi.service`