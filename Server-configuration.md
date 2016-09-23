# Server Configuration

We used two Digital Ocean droplets (test and production), both running Ubuntu 16.04. 


## Create new user
You should always avoid using root wherever possible, so we'll create a new Unix user and give that user sudo privileges.
`adduser nsbot`
It's OK to leave all the fields blank, but enter a strong password when prompted. 

## Give all team members server access 
SSH into server using the new user account you created above, and set up ssh keys.

```
mkdir ~/.ssh
vim ~/.ssh/authorized_keys
```

Add one *public* ssh key per line (one for each team member who needs access to the server).

TODO: Disable root ssh? 




## Install the basics

``` bash
sudo apt update
sudo apt install git
sudo apt install python3-pip
sudo pip3 install pip --upgrade --force-reinstall
```

The last line re-installs pip using pip. This means that
* We get the latest version (the apt version is often out of date)
* It aliases pip to always use pip3 (after apt install `pip` is not registered)

## Install VirtualEnv
``` bash
sudo pip install virtualenv
```
That's the only library we'll install with sudo. All other Python libraries should be installed using the `--user` flag (`pip install example --user`) or in a virtualenvironment

## Create a working virtual environment
```
mkdir ~/virtualenvs
cd ~/virtualenvs
virtualenv nsenv
source nsenv/bin/activate
```

## Install Postgresql 
```
sudo apt update
sudo apt install postgresql
sudo apt install libpq-dev
pip install sqlalchemy
pip install psycopg2 
```