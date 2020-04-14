## How to start 

Install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/) and that's all. The virtual machine needs at least 6GB of memory.

For an [opensuse](https://www.opensuse.org/) based demo setup, run:

```bash
vagrant --config=demo --os=suse up
```

Or if you want to try a beta version of an [fedora](https://getfedora.org/) based demo setup, run:

```bash
vagrant --config=demo --os=fedora up
```

If the deployment is done, add the folowing entries to your host file.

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

As everything is ready, open https://smartserver.test/ in your webbrower and login with username "testuser" and password "test".

Maybe you have to accept the certificate for all individual subdomains separately, because they are selfsigned in the demo setup.

### Start with your own configuration

If you want to create your own setup, continue with reading [how to create your own setup](./Setup:-Create)
