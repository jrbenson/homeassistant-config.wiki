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