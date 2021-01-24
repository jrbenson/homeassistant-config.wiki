This guide does a step-by-step walkthrough for installing Home Assistant on Ubuntu 18.04 Bionic Beaver. It is very similar to the advanced install guide provided on the Home Assistant site with a few tweaks added here and there for efficiency and to combine steps like the service install that are captured across other guides.

## Installation

From a clean install of Ubuntu 18.04 first update and upgrade via apt:
```bash
sudo apt update
sudo apt upgrade -y
```
Install dependencies for Home Assistant:
```bash
sudo apt install python3 python3-venv python3-pip -y
```

Install dependencies for Z-Wave setup. Both libpython3.6-dev and python3.6-dev should be installed already, but just in case:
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
```e

Create the virtual environment and activate it:
```bash
python3 -m venv /srv/homeassistant
source /srv/homeassistant/bin/activate
```

Change to the virtual environment directory:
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


## Upgrading
To upgrade assume the homeassistant user and virtual environment and use pip to upgrade:
```bash
sudo -u homeassistant -H -s
source /srv/homeassistant/bin/activate
pip3 install --upgrade homeassistant
```

## Upgrade Python Version
Install desired version of python first.
```bash
sudo apt install python3.7
sudo apt install python3.7-dev
sudo apt install python3.7-venv

systemctl stop home-assistant@homeassistant

cd /srv
sudo mv homeassistant homeassistant_old
sudo mkdir homeassistant
sudo chown homeassistant:homeassistant homeassistant

sudo -u homeassistant -H -s
cd /srv/homeassistant
python3.7 -m venv .

source bin/activate

pip install --upgrade pip
python3.7 -m pip install mysqlclient
python3.7 -m pip install homeassistant
pip install home-assistant-frontend

exit
```

If mysqlclient doesn't install correctly install the underlying dev libs first:
```
sudo apt install libmysqlclient-dev
sudo apt-get install python3.6-dev 
sudo apt-get install mysql-client
sudo apt-get install libsqlclient-dev
sudo apt-get install libssl-dev
```

## Restarting
The web client can restart the server, but it always throws an error and sometimes doesn't work. This will generally always work:
```bash
sudo systemctl restart home-assistant@homeassistant
```