# Installation

## Installation video

[![Instalation video](https://img.youtube.com/vi/qvM92LcyC5M/0.jpg)](https://www.youtube.com/watch?v=qvM92LcyC5M)

## Ansible

### Instalation

Zammad is installed via an Ansible script. This script is located at this [repo](https://github.com/RTvsBT/AnsiblePlaybooks).
The ansible script will install all the packages and repo's that are needed to set up the Zammad server. 

### Problems

The Ansible script could potentially show errors. Try running it for a second time and see if the error persists. If it does try to figure it out via googling.

## Configure Zammad

First, you need to add a host entry to your hosts file. 
* Windows: Go to `C:\Windows\System32\drivers\etc\hosts` and edit it in an editor that has administrator privileges.
* Linux: Go to `\etc\hosts` and edit it in an editor that has superuser/root privileges.

If you have opened the hosts file on your system add the following: `[IP_OF_ZAMMAD] zammad.cs-workshop.lab`

After you have successfully done that you can go to [zammad.cs-workshop.lab](http://zammad.cs-workshop.lab) and configure the system.

### Initial setup

At first, you get a setup screen.

![Setup screen](https://imgur.com/a/Bko0uM2)