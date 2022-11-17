LOCKSS Dashboard
Introduction
# LOCKSS Dashboard

## Introduction

The LOCKSS Dashboard is an application developed by Anthony Leroy with the SAFE LOCKSS group based in Belgium. It allows for quick and easy graphical views of the LOCKSS network, including storage usage by member organization, number of AUs, and more.

This page will be used to document specific nuances with the setup as well as the steps that partner organizations must follow in order to be added to the dashboard.
Setup Issues

## Setup Issues

Do these steps before following the instructions provided on GitHub when installing on an Ubuntu system.

First, the Ubuntu repos contain docker-compose 1.25. The Dashboard requires 1.27 or later, so this must be installed manually:

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`

`docker-compose --version`

Next, the default port for Postgresql much be changed from 5432 by editing the file /etc/postgresql/12/main/postgresql.conf
After changing the default port, restart Postgresql:

`sudo systemctl restart postgresql`

It is also worth noting that the default options for the LOCKSS boxes can be changed by editing the file /opt/plnmonitor/plnmonitor-daemon
/src/org/lockss/plnmonitordaemon/plnmonitordaemon.java

However, this does not appear to work. Instead, enter the server information when prompted. If you click Enter without entering any information it will use the default.

This information includes the default server name and location. The physical location of the server is automatically scraped, so the GPS coordinates do not need to be changed.

## Steps for Partner Organizations
In order to add a box to the dashboard there are some firewall rules that need to be set and a debug account must be created.
First, make sure the border firewall and device firewall are set to allow access to port 8081 from the dashboard server.
Next, log into your LOCKSS box by going to it in your browser(i.e. FQDM:8081) and select Admin Access Control, then add the dashboard server to the bottom of the list:

`#<DashboardServerName>`
`<DashboardIPAddress>`

After adding this, go back to the main webpage and select User Accounts > enter debug as the username and click Add User.

Generate a random 20 character password and enter it here. This password will need to be sent to the technical resource in charge of your Dashboard instance.

Check the box "View Debug Info" and click Add User.


Once the firewall rules are set and we have the password we can add the box to the dashboard.

## Sources
[https://github.com/Cross-PLN-Technical-Working-Group/safepln-lockssdashboard/blob/main/README.md](https://github.com/Cross-PLN-Technical-Working-Group/safepln-lockssdashboard/blob/main/README.md)
