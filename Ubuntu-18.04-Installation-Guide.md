# Setup Home Assistant with Z-Wave for Ubuntu 18.04
From a clean install first update and upgrade via apt:
```bash
sudo apt update
sudo apt upgrade -y
```
Install dependencies for Home Assistant:
```bash
sudo apt install python3 python3-venv python3-pip -y
```

Install dependencies for Z-Wave setup:
```bash
sudo apt install libudev-dev libpython3.6-dev python3.6-dev -y
```

Create "homeassistant" user with its own home folder as a member of the dialout group for Z-Wave support:
```bash
sudo useradd -rm homeassistant -G dialout
```

Join main user to homeassistant personal group and give read/write permission to home/homeassistant directory (easier to work with configs later):
```bash
sudo usermod -a -G homeassistant [main username]
sudo chmod 770 -R /home/homeassistant
```

Create directory for homeassistant server and make homeassistant the owner:
```bash

sudo mkdir /srv/homeassistant
sudo chown homeassistant:homeassistant /srv/homeassistant
```

Assume the homeassistant user account:
```bash
sudo -u homeassistant -H -s
```

Create the virtual environment and activate it:
```bash
python3 -m venv /srv/homeassistant
source /srv/homeassistant/bin/activate
```

Change to the virtual environment dirctory:
```bash
cd /srv/homeassistant
```

Install wheel and homeassistant and then launch homeassistant:
```bash
python3 -m pip install wheel
pip3 install homeassistant
hass
```

Open another terminal window to setup homeassistant in daemon process using systemd. Create and open a service file:
```bash
sudo nano -w /etc/systemd/system/home-assistant@homeassistant.service
```

Copy this into the file and save it:
```
[Unit]
Description=Home Assistant
After=network-online.target

[Service]
Type=simple
User=%i
ExecStart=/srv/homeassistant/bin/hass -c "/home/homeassistant/.homeassistant"

[Install]
WantedBy=multi-user.target
```

Reload systemd to have the new service discovered:
```bash
sudo systemctl --system daemon-reload
```

Enable the service to load on start running under the homeassistant user and check status:
```bash
sudo systemctl enable home-assistant@homeassistant
sudo systemctl status home-assistant@homeassistant
```

Restart the system and confirm that service is correctly loaded automatically.

# Home Assistant Restart
The web client can restart the server, but it always throws an error and sometimes doesn't work. This will generally always work:
```bash
sudo systemctl restart home-assistant@homeassistant
```

# Home Assistant Upgrade
To upgrade assume the homeassistant user and virtual environment and use pip to upgrade:
```bash
sudo -u homeassistant -H -s
source /srv/homeassistant/bin/activate
pip3 install --upgrade homeassistant
```

# USPS Component
Install Chrome. Extract ChromeDriver latest version into usr\bin. Set owner to root and make it executable:
```bash
sudo chown root:root /usr/bin/chromedriver
sudo chmod +x /usr/bin/chromedriver
```

# Amcrest Cameras
Install ffmpeg:
```bash
sudo apt install ffmpeg -y
```
Add ffmpeg to configuration:
```bash
ffmpeg:
  ffmpeg_bin: /usr/bin/ffmpeg
```