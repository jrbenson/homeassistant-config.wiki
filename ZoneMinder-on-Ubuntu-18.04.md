This guide does a step-by-step walkthrough for installing ZoneMinder on Ubuntu 18.04 Bionic Beaver.

## Installation

Add the ZoneMinder PPA to apt repository lists and install.
```bash
sudo add-apt-repository ppa:iconnor/zoneminder-master
sudo apt-get update
sudo apt install zoneminder
```

Break the symbolic link to the MySQL configuration file if it hasn't been already.
```bash
sudo rm /etc/mysql/my.cnf
sudo cp /etc/mysql/mysql.conf.d/mysqld.cnf /etc/mysql/my.cnf
```

Edit the configuration file and add ```sql_mode = NO_ENGINE_SUBSTITUTION``` in the [mysqld] section (line 32).
```bash
sudo gedit /etc/mysql/my.cnf
```

Restart the MySQL server.
```bash
sudo systemctl restart mysql
```

Create the ZoneMinder MySQL database.
```bash
sudo mysql -uroot -p < /usr/share/zoneminder/db/zm_create.sql
sudo mysql -uroot -p -e "grant all on zm.* to 'zmuser'@localhost identified by 'zmpass';"
sudo mysqladmin -uroot -p reload
```

Set permissions and capabilities.
```bash
sudo chmod 740 /etc/zm/zm.conf
sudo chown root:www-data /etc/zm/zm.conf
sudo adduser www-data video
sudo a2enmod cgi
sudo a2enconf zoneminder
sudo a2enmod rewrite
sudo chown -R www-data:www-data /usr/share/zoneminder/
```

Set timezone in PHP configuration file in the [Date] section (line 939) with the correct timezone.
```bash
sudo gedit /etc/php/7.2/apache2/php.ini
```
List of US timezones:
* Eastern - America/New_York
* Central - America/Chicago
* Mountain - America/Denver
* Mountain no DST - America/Phoenix
* Pacific - America/Los_Angeles
* Alaska - America/Anchorage
* Hawaii - America/Adak
* Hawaii no DST - Pacific/Honolulu

Enable and start the zoneminder service.
```bash
sudo systemctl enable zoneminder
sudo service zoneminder start
```

Restart the Apache2 server.
```bash
sudo service apache2 reload
```

Confirm ZoneMinder is running on http://localhost/zm/

## Dedicated Disk

Create a partition and format a drive if one doesn't exist already.

To create a permanent mounting add ```/dev/sdb1     /storage      ext4      defaults  0   0``` to the ```/etc/fstab``` file.
```bash
sudo gedit /etc/fstab
```

Create folders for ZoneMinder content.
```bash
sudo mkdir /storage/zm
sudo mkdir /storage/zm/events
sudo mkdir /storage/zm/images
```

```bash
sudo chown -R root:www-data /storage/zm/events
sudo chown -R root:www-data /storage/zm/images
```

Create a new config file for ZoneMinder.
```bash
sudo gedit /etc/zm/conf.d/storage.conf
```

Include these lines in the configuration file:
```bash
ZM_DIR_EVENTS=/storage/zm/events
ZM_DIR_IMAGES=/storage/zm/images
```

Restart ZoneMinder.
```bash
sudo systemctl stop zoneminder
sudo systemctl start zoneminder
```

## Uninstallation
```bash
sudo su
service zoneminder stop
apt remove zoneminder
apt purge zoneminder
apt autoremove
mysql -u root -p
mysql> DROP DATABASE zm;
mysql> \q
```

## References
https://bkjaya.wordpress.com/2018/05/22/how-to-install-zoneminder-v1-31-44-on-ubuntu-18-04-lts/
https://zoneminder.readthedocs.io/en/stable/installationguide/ubuntu.html
https://zoneminder.readthedocs.io/en/latest/installationguide/dedicateddrive.html