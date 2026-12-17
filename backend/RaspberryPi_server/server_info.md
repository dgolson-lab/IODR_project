# Olson Lab IODR Server

This markdown file contains important information about the Olson Lab IODR Server which hosts the database for the IODR project.

## User Login
1. Connect to Dartmouth's eduroam network or to Dartmouth's VPN GlobalProtect
2. Login to the admin user of the server using the following ssh command:
```
ssh olsonlab-iodr-admin@olsonlab-iodr.kiewit.dartmouth.edu
```
3. Enter the following password for the admin user of the server (SENSITIVE INFO, DO NOT SHARE):

`thermocellum`

## Server Setup
1. Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Run the imager and follow the on-screen prompts
    1. Choose Raspberry Pi 5 model
    2. Choose Raspberry Pi OS (64-bit) operating system
    3. Select SD card
    4. Enter hostname `olsonlab-iodr`
    5. Create a user. See User Login section for more information.
    6. Connect to WiFi. See Dartmouth IoT Network section for more information.
    7. Enable SSH with password authentication
    8. Finalize write
3. Boot up the server. If SSH is not working properly through the Dartmouth network, consider connecting an ethernet cable directly from the server to your computer to login.

### InfluxDB v2 Docker Container Setup
1. Install docker
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```
2. Add uesr to docker group, then logout and log back in
```
sudo usermod -aG docker $USER
```
Optionally, verify docker installation with `docker --version`
3. Create a directory for the docker container
```
mkdir influxdb2
```
4. Create a persistent directory to store the data from InfluxDB
```
mkdir -p ./influxdb2/data
mkdir -p ./influxdb2/config
```
5. Download the latest InfluxDB v2 image
```
docker pull influxdb:2
```
6. Run the InfluxDB container
```
docker run -d \
  --name influxdb2 \
  -p 8086:8086 \
  -v ~/influxdb2/data:/var/lib/influxdb2 \
  -v ~/influxdb2/config:/etc/influxdb2 \
  --restart unless-stopped \
  influxdb:2
```
Verify the container is running with `docker ps`

### InfluxDB Dashboard Setup
1. Use a browser to open the InfluxDB graphical interface with `http://olsonlab-iodr.kiewit.dartmouth.edu:8086`
2. Setup the InfluxDB settings with the following configurations (SENSITIVE INFO, DO NOT SHARE):
- Organization:      olsonlab
- User:              olsonlab-iodrserver-admin
- Password:          thermocellum

### Frontends
The server hosts two frontends that display IODR data: one reads from the local InfluxDB and the other reads from ThingSpeak in the cloud. Each is a Flask application started with `python IODR_test7.py` and runs as its own systemd service. Both are currently hosted on the LAN only.

| Service | Data source | URL |
|---|---|---|
| `iodr-frontend-influxdb` | Local InfluxDB | http://olsonlab-iodr.kiewit.dartmouth.edu:8050 |
| `iodr-frontend-thingspeak` | ThingSpeak (cloud) | http://olsonlab-iodr.kiewit.dartmouth.edu:8051 |

Use `systemctl list-units --type=service --state=running` to check which services are running.

#### Setting up a frontend
Repeat these steps for each frontend, replacing `<name>` with `influxdb` or `thingspeak`.

1. Make sure the InfluxDB container is running (`docker ps`). This is required for the `influxdb` frontend only.
2. Place the frontend code in its own directory, for example `~/iodr-frontend-<name>`. The directory must contain `IODR_test7.py`.
3. Create a virtual environment and install the dependencies:
```
cd ~/iodr-frontend-<name>
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```
4. Test the app manually before creating the service:
```
python IODR_test7.py
```
Open the URL from the table above in a browser, then stop the app with `Ctrl+C`.
5. Create the systemd service file:
```
sudo nano /etc/systemd/system/iodr-frontend-<name>.service
```
with the following contents (for the `influxdb` frontend, keep `docker.service` in the `After=` and `Requires=` lines; for `thingspeak`, remove it):
```
[Unit]
Description=IODR frontend (<name>)
After=network-online.target docker.service
Wants=network-online.target
Requires=docker.service

[Service]
Type=simple
User=olsonlab-iodr-admin
WorkingDirectory=/home/olsonlab-iodr-admin/iodr-frontend-<name>
ExecStart=/home/olsonlab-iodr-admin/iodr-frontend-<name>/venv/bin/python IODR_test7.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
7. Load, enable (start on boot), and start the service:
```
sudo systemctl daemon-reload
sudo systemctl enable iodr-frontend-<name>
sudo systemctl start iodr-frontend-<name>
```
8. Verify it is running:
```
sudo systemctl status iodr-frontend-<name>
```

#### Managing the services
- Restart after a code change: `sudo systemctl restart <service name>`
- Stop a service: `sudo systemctl stop <service name>`
- View logs: `journalctl -u <service name> -f`

## Dartmouth IoT Network
The server is connected to the Dartmouth IoT network so that the IODR devices are able to send data to the server through the local network. Use the following credentials to connect to this network (SENSITIVE INFO, DO NOT SHARE):
- SSID:         `Dartmouth IoT`
- Password :    `Chewable740DEJECTED%^_jogging846Swifter`

## Hardware used in this project
- Raspberry Pi 5 Model B Rev 1.0
The device is currently located on the bench belonging to Professor Olson in the Lynd Lab.

## Miscellaneous

- `commit_script.sh` is used by Joao for committing changes to the remote repo for each frontend. 
- `PAT.txt` is the token used by Joao for pushing commits. DO NOT SHARE. DO NOT USE.
- The `backup` folder contains the a working version of each frontend.
