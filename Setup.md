## How to start 

Install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/) and that's all. The virtual machine needs at least 6GB of memory.

For an [opensuse](https://www.opensuse.org/) based demo setup, run:

```bash
vagrant --config=demo --os=suse up
```

For an [almalinux (rhel)](https://almalinux.org) based demo setup, run:

```bash
vagrant --config=demo --os=alma up
```

Or for an [ubuntu](https://ubuntu.com/) based demo setup, run:

```bash
vagrant --config=demo --os=ubuntu up
```

If the deployment is done, add the following entries to your host file.

```bash
192.168.56.50   smartserver.test
192.168.56.50   alertmanager.smartserver.test
192.168.56.50   grafana.smartserver.test
192.168.56.50   influxdb.smartserver.test
192.168.56.50   librenms.smartserver.test
192.168.56.50   libreoffice.smartserver.test
192.168.56.50   netdata.smartserver.test
192.168.56.50   nextcloud.smartserver.test
192.168.56.50   openhab.smartserver.test
192.168.56.50   prometheus.smartserver.test
192.168.56.50   speedtest.smartserver.test
```

As everything is ready, open https://smartserver.test/ in your webbrower and login with the following credentials

User with admin privileges: 

* username: testuser1
* password: test12345

User with default privileges, e.g. for your family members

* username: testuser2
* password: test12345

The third user can only use services like samba, but can't login into the webui

* username: testuser3
* password: test12345

For an ssh login run

```bash
ssh root@127.0.0.1 -p 2222
```

There is no password needed, because vagrant installed a key based authentication during deployment.

### Accepting self signed certificates

To get everything working, you have to accept the certificate for all individual subdomains separately, because they are selfsigned in the demo setup. 

The problem there is, that it is not possible to accept the certificates for all subdomains from inside the webui. The webui is using iframes and the browser does not allow accepting certificates inside an iframe.

So you have to open each individual subdomain directly in your browser and accept it there.

* https://smartserver.test
* https://alertmanager.smartserver.test
* https://grafana.smartserver.test
* https://influxdb.smartserver.test
* https://librenms.smartserver.test
* https://libreoffice.smartserver.test
* https://netdata.smartserver.test
* https://nextcloud.smartserver.test
* https://openhab.smartserver.test
* https://prometheus.smartserver.test
* https://speedtest.smartserver.test


### Start with your own configuration

If you want to create your own setup, read [how to create your own setup](./Setup:-Create)
