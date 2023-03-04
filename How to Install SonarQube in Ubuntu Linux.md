### How to Install Sonarqube in Ubuntu Linux
## Prerequsites 
Virtual Machine running Ubuntu 22.04 or newer
## Install Postgresql 15
```
sudo apt update

sudo apt upgrade

sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

wget -qO- https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo tee /etc/apt/trusted.gpg.d/pgdg.asc &>/dev/null

sudo apt update

sudo apt-get -y install postgresql postgresql-contrib

sudo systemctl enable postgresql
```
### Create Database for Sonarqube
```
sudo passwd postgres
su - postgres

createuser sonar
psql 
ALTER USER sonar WITH ENCRYPTED password 'sonar';
CREATE DATABASE sonarqube OWNER sonar;
grant all privileges on DATABASE sonarqube to sonar;
\q

exit
```
