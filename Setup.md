## How to start 

Install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/) and that's all. The virtual machine needs at least 6GB of memory.

For an [opensuse](https://www.opensuse.org/) based demo setup, run:

```bash
vagrant --config=demo --os=suse up
```

For an [fedora](https://getfedora.org/) based demo setup, run:

```bash
vagrant --config=demo --os=fedora up
```

Or for an [ubuntu](https://ubuntu.com/) based demo setup, run:

```bash
vagrant --config=demo --os=ubuntu up
```

If the deployment is done, add the following entries to your host file.

```bash
192.168.1.50    smartserver.test
192.168.1.50    nextcloud.smartserver.test
192.168.1.50    onlyoffice.smartserver.test
192.168.1.50    kibana.smartserver.test
192.168.1.50    openhab.smartserver.test
192.168.1.50    netdata.smartserver.test
192.168.1.50    grafana.smartserver.test
192.168.1.50    ba.smartserver.test
```

As everything is ready, open https://smartserver.test/ in your webbrower and login with username "testuser1" and password "test12345".

### Accepting self signed certificates

To get everything working, you have to accept the certificate for all individual subdomains separately, because they are selfsigned in the demo setup. 

The problem there is, that it is not possible to accept the certificates for all subdomains from inside the webui. The webui is using iframes and the browser does not allow accepting certificates inside an iframe.

So you have to open each individual subdomain directly in your browser and accept it there.

### Start with your own configuration

If you want to create your own setup, read [how to create your own setup](./Setup:-Create)
