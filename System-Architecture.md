from Michael's email..

> When internet access is available:

> 1) Set up AWS EC2 nano server, install kiosk software, set up subdomain on Dreamhost. I'm hoping that we can use a single instance for all kiosks, but I need to test that this is feasible/secure. Runs about 0/year for a Linux nano server.
> 2) Set up replication between mongo databases. The cloud server will serve as the 'master' database, any kiosks associated with it as 'slaves'. Any changes made to the cloud instance will thus be instantaneously reflected on the kiosks, barring network problems.
> 3) Since replication requires that all databases in the replica set be addressable by each other, setting up VPN is necessary. The easiest solution is to add the cloud server to the Hamachi network set up for each installation.
> 4) Users will edit via public url, eg http://hallock-kiosk.moeyinc.com/edit

> When no internet access is available:

> 1) Where there are two or more kiosks with identical content, designate one kiosk as master and set up mongo replication between them.
> 2) Depending on network configuration, users will access the server by hostname (eg, http://thacher-kiosk1:3000/edit) or ip address (eg http://10.1.1.100:3000/edit). In the latter case, it will likely be necessary to set up DHCP reservations.