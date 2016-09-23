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




## Install software

``` bash
sudo apt update
sudo apt install git
sudo apt install python3-pip
sudo pip3 install pip -u --force-reinstall
```