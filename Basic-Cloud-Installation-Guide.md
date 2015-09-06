Scalarm Installation Guide - basic cloud deployment
===================================================

This installation guide is intended for deploying basic Scalarm installation (not load-balanced) on cloud (IaaS).

The exaple cloud is OpenNebula-based PL-Grid Cloud (https://docs.cyfronet.pl/display/PLGDoc/Cloud+Computing).

General - prepare generic Scalarm image
---------------------------------------
> You can skip this step, if you have access to prepared Scalarm images.

### Start a generic image instance

> If you are new to PL-Grid cloud, read docs at: https://docs.cyfronet.pl/display/PLGDoc/Cloud+Computing

Start an Ubuntu 14.04 instance from ``PLG_Ubuntu1404`` image with ID: ``336`` by creating a template file:

```
NAME = "scalarm-tutorial"
CPU    = 0.2
VCPU = 1
MEMORY = 1024
CONTEXT = [
  SSH_KEY="<YOUR_PUBLIC_SSH_KEY>"
]
DISK = [ IMAGE_ID = 336 ]
NIC = [ NETWORK_ID = 4 ]
OS = [ ARCH = "x86_64" ]
```

Note, that ``<YOUR_PUBLIC_SSH_KEY>`` should be in format of ``~/.ssh/authorized_keys``.

Name this file ``scalarm.template`` and put it in UI home directory.
Start the instance with:

```
onevm create scalarm.template
```

A new instance should be created and unique ID will be printed, e.g.:

```
ID: 11841
```

Wait for machine start, checking it's state:

```
[plgjliput@zeus plcloud]$ onevm list
    ID USER     GROUP    NAME            STAT UCPU    UMEM HOST             TIME
 11842 plgjlipu users    scalarm-tutoria runn    0      0K plg-cloud-   0d 00h01
```

Check it's IP address:

```
[plgjliput@zeus plcloud]$ onevm show scalarm-tutorial | grep 'IP='
  IP="172.16.72.60",
```

Now you can connect to the machine from host with PL-Grid VPN configured (https://docs.cyfronet.pl/display/PLGDoc/VPN) or redirect 22 port:

```
[plgjliput@zeus plcloud]$ oneport -A -a 172.16.72.60 -p 22
Port redirected:
Public IP: 149.156.10.32
Public port: 18587
Private IP: 172.16.72.60
Private port: 22

[plgjliput@zeus plcloud]$ ssh -i ~/.ssh/id_rsa -p 18587 root@149.156.10.32
```

> Note: If you have problems with ``LC_*`` on machine, use:

> ``export LANGUAGE=en_US.UTF-8``

> ``export LANG=en_US.UTF-8``

>``export LC_ALL=en_US.UTF-8``

> on client machine

For more info see PL-Grid Cloud docs: https://docs.cyfronet.pl/display/PLGDoc/Cloud+Computing

### Create non-root user with sudo privileges

After logging-in onto machine, create new user:

```
root@plgubuntu:~# adduser scalarm
Adding user `scalarm' ...
Adding new group `scalarm' (1000) ...
Adding new user `scalarm' (1000) with group `scalarm' ...
Creating home directory `/home/scalarm' ...
Copying files from `/etc/skel' ...
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
Changing the user information for scalarm                                                                                                   (...)
Is the information correct? [Y/n]
```

Add ``scalarm`` user to ``sudo`` group:

```
root@plgubuntu:~# usermod -a -G sudo scalarm
```

Re-login to machine using newly created ``scalarm`` user.

### Install dependencies

Note, that not all dependencies presented here are required in all service, but creating machine with all dependencies facilitates further deployment.

#### Some basic packages

It's always good to have up-to-date packages.

Also R distribution should be installed for Experiment Manager and Data Explorer.

```
sudo apt-get update && sudo apt-get -y dist-upgrade
sudo apt-get install -y curl r-base-core sysstat nginx-extras git vim nginx wget r-base
```


#### ``gsissh`` from Globus Toolkit (only if you want PL-Grid workers support in Experiment Manager)

```
wget http://toolkit.globus.org/ftppub/gt6/installers/repo/globus-toolkit-repo_latest_all.deb
sudo dpkg -i globus-toolkit-repo_latest_all.deb
sudo apt-get -y install gsi-openssh-clients
```

#### Ruby Version Manager (RVM)

Scalarm currently uses Ruby MRI 2.1.x.

Ruby packages in Ubuntu are often out-dated. We will use RVM from rvm website instead:

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 && \curl -sSL https://get.rvm.io | bash -s stable --ruby=2.1
source /etc/profile.d/rvm.sh
```

### Create image from running instance

The machine have basic dependencies installed, so we can save it's image. Please follow the PL-Grid cloud tutorial to save image.

On ui.cyfronet.pl machine:

```
[plgjliput@zeus plcloud]$ onevm saveas scalarm-tutorial 0 scalarm-tutorial-1
Image ID: 345
[plgjliput@zeus plcloud]$ onevm shutdown scalarm-tutorial
```
Wait few minutes for image creation.
```
[plgjliput@zeus plcloud]$ oneimage show scalarm-tutorial-1 | grep STATE
STATE          : lock    
```

```
[plgjliput@zeus plcloud]$ oneimage show scalarm-tutorial-1 | grep STATE
STATE          : rdy    
```

Start virtual machine instances for all services
------------------------------------------------

### Edit virtual machine template to use new image

```
NAME = "scalarm"
CPU    = 0.2
VCPU = 1
MEMORY = 2048
CONTEXT = [
  SSH_KEY="<YOUR_PUBLIC_SSH_KEY>"
]
DISK = [ IMAGE_ID = "scalarm-tutorial-1" ]
NIC = [ NETWORK_ID = 4 ]
OS = [ ARCH = "x86_64" ]
```

### Create virtual machine instances and open port to public

For each started instance, name of instance in template should be changed.

Each instance should have also port 22 opened.

Services and ports to open:
* information_service -> 11300
* experiment_manager -> 443
* storage_manager -> 20000
* data_explorer -> 25000
* experiment_supervisor -> 21000


```
onevm create scalarm.template
oneport -A -a <INSTANCE_IP_ADDRESS> -p <SERVICE_PORT>
```

##### Prepare generic Bash source file with environment variables

```
INFORMATION_SERVICE_URL=<INFORMATION_SERVICE_IP_ADDRESS>
INFORMATION_SERVICE_LOGIN=...
INFORMATION_SERVICE_PASSWORD=...
DB_KEY_BASE=...
MONGO_USERNAME=...
MONGO_PASSWORD=...
```

##### Prepare nginx configuration files

```
# ================ SCALARM STORAGE MANAGERS
upstream <SERVICE_NAME> {
  server unix:/tmp/<SERVICE_NAME>.sock;
}

server {
  listen 20000 ssl;
  client_max_body_size 0;

  ssl_certificate /etc/nginx/server.crt;
  ssl_certificate_key /etc/nginx/server.key;

  ssl_session_timeout 30m;

  location / {
    proxy_pass http://<SERVICE_NAME>;

    proxy_set_header SSL_CLIENT_S_DN $ssl_client_s_dn;
    proxy_set_header SSL_CLIENT_I_DN $ssl_client_i_dn;
    proxy_set_header SSL_CLIENT_VERIFY $ssl_client_verify;
    proxy_set_header SSL_CLIENT_CERT $ssl_client_cert;
    proxy_set_header X-Real-IP  $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Proto https;

    break;
  }
}
```