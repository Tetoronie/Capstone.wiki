# Sprint 2
### Deliverable Statement
Implement the Resource Public Key Infrastructure to secure the BGP environment by validating legitimate routes from authorized routers. BGP routers would be able to legitimately claim their advertised prefixes, and any other routers that advertise these authorized routes would be marked invalid.
### Objectives:
* Setup RPKI certificate authority using Krill
* Setup RPKI validator/servers to relay RPKI data to routers
* Configure Route Origin Validation on BGP routers
* Perform BGP attacks against secured routers

# Documentation
## Install Routinator
Routinator is a free, open-source RPKI Relay or RPKI server. RPKI servers are used to validate the RPKI data, which includes routes origin authorizations, routes, certificates, etc. This validates that this data is legit and that received BGP advertisements and routes have a proper authorization. This data is then fed back to the BGP routers it is connected to, so the router knows where to send traffic to the correct location.

### Install with Ubuntu
Add the package to your sources file, located at **/etc/apt/sources.list**. Append the appropriate package based on your OS to the bottom of the file. **Ubuntu focal main** is used in this setup
```
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/debian/ stretch main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/debian/ buster main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ xenial main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ bionic main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ focal main
```

Run the following commands to install Routinator:
```
sudo apt update
sudo apt install gnupg2
sudo wget -qO- https://packages.nlnetlabs.nl/aptkey.asc | sudo apt-key add -
sudo apt install routinator
```

Initialize Routinator:
```
sudo routinator-init --accept-arin-rpa
sudo systemctl enable --now routinator
```
Routinator needs a C toolchain for some of its libraries. It also requires rust, however rust is already included in our version of Ubuntu.
Install dependencies:
```
C Toolchain: sudo apt install build-essential

# Not needed if rust 1.42 or greater is already installed
Install Rustup: curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup update
```
To test Routinator, run the following command. This will connect to the RPKI trust anchors and download the contents of the RPKI repositories to your machine. 
```
routinator --vv vrps
```
With Routinator running and the RPKI data downloaded, we can connect a VyOS router to it:

```
Configure
set protocol rpki cache <address> port 3323
set protocol rpki cache <address> address <address>
commit
save
```
The default port used by Routinator is '3823' but this can be changed through configs.

With the RPKI Validator, routes will be marked 'valid', 'invalid', or 'notfound'. We want valid routes to be accepted and we can still accept the 'notfound' routes as they are likely non-malicious routes that have not adopted RPKI.
```
set policy route-map ROUTES-IN rule 10 action 'permit'
set policy route-map ROUTES-IN rule 10 match rpki 'valid'
set policy route-map ROUTES-IN rule 10 set local-preference '300'
set policy route-map ROUTES-IN rule 20 action 'permit'
set policy route-map ROUTES-IN rule 20 match rpki 'notfound'
set policy route-map ROUTES-IN rule 20 set local-preference '125'
set policy route-map ROUTES-IN rule 30 action 'deny'
set policy route-map ROUTES-IN rule 30 match rpki 'invalid'
```

## Install Krill RPKI CA
This setup uses ubuntu 20.04 focal.

Add the package to your sources file, located at **/etc/apt/sources.list**. Append the appropriate package based on your OS to the bottom of the file. Ubuntu focal main is used in this setup
```
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/debian/ stretch main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/debian/ buster main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ xenial main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ bionic main
deb [arch=amd64] https://packages.nlnetlabs.nl/linux/ubuntu/ focal main
```

Add the repository signing key to your trusted keys:
```
sudo wget -qO- https://packages.nlnetlabs.nl/aptkey.asc | sudo apt-key add -
```

Install krill:
```
sudo apt update
sudo apt install krill
```

Modify /etc/krill.conf and add/uncomment/modify the lines:
```
service_uri = "https://_____:3000/"
repo_enabled = True
rsync_base = "rsync://repo.chris.com/repo/"
rrdp_service_uri = "https://repo.chris.com/rrdp/"
auth_token = "PASSWORD"
```

rsync config

Edit /etc/rsyncd.conf:
```
uid = nobody
gid = nogroup
max connection = 50
socket options = SO_KEEPALIVE

[repo]
path = /var/lib/krill/data/repo/rsync/current/
comment = RPKI Repository
read only = yes
```


Need a webserver with a valid TLS certificate. I used nginx
`sudo apt install nginx`



## Create an HTTPS Certificate

**Create CA keys:**
```
openssl genrsa -des3 -out CA.key 2048
openssl req -x509 -new -nodes -key CA.key -sha256 -out CA.pem
```

**Create and sign keys for Krill:**
```
openssl genrsa -out repo.chris.com.key 2048
openssl req -new -key repo.chris.com.key -out repo.chris.com.csr
```
Create a config file named repo.chris.com.ext, write this into the file:

```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = repo.chris.com
```

Now sign the keys and create a certificate:

`openssl x509 -req -in repo.chris.com.csr -CA CA.pem -CAkey CA.key -CAcreateserial -out repo.chris.com.crt -sha256 -extfile repo.chris.com.ext`


## DNS
Krill can get upset without DNS so we should set up DNS to use instead of IP addresses. My DNS setup:
* repo.chris.com: 172.16.1.10 (RPKI Repository)
* rfc8181.chris.com: 172.16.1.11 (Publication Server/CA)

[This](https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-private-network-dns-server-on-ubuntu-18-04) guide will take you through the steps if needed.

# Progress and review
After trying many different options and configurations, I have been unable to figure out how to create a local RPKI repository, publisher and CA that works in my lab environment. At this point I am not sure how doable it is, as RPKI is meant to be a public service where the repository of all the authorized zones are stored by the regions internet registry, and is read by validators around the internet. There is not much support or documentation for hosting this kind of infrastructure and system yourself.
However, I did learn a lot of how the RPKI is setup and how it should look and work when correctly configured. I was able to install "Routinator" by NLNetlabs on an ubuntu server to see how it works and understand its process. This would then be connected to a router, which would be configured to point to the validator for RPKI data. If you need to create your own RPKI CA for handing out authorizations to your own networks that can be done with "Krill" by NLNetlabs. This is more commonly done by ISPs where you can use their RPKI CA's to authorize your BGP prefix, which are then pushed up to the internet registry repositories. 

# Resources
* https://docs.gns3.com/docs/emulators/adding-vmware-vms-to-gns3-topologies/#add-a-virtual-machine-to-vmware-workstation-local-server
* https://rpki.readthedocs.io/en/latest/krill/publication-server.html
* https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-18-04
* http://nginx.org/en/docs/http/configuring_https_servers.html
* https://nsrc.org/workshops/2019/mnnog1/riso/agenda.html
