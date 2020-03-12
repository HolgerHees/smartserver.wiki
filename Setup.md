### How to start 

Install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/). The virtual machine needs at least 6GB of memory. On production I run it on a 4 core atom processor with 32GB memory, but 16GB should be fine too.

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
192.168.1.50    kibana.smartserver.test
192.168.1.50    openhab.smartserver.test
192.168.1.50    netdata.smartserver.test
192.168.1.50    grafana.smartserver.test
192.168.1.50    ba.smartserver.test
```

As everything is ready, open https://smartserver.test/ in your webbrower and login with username "testuser" and password "test".

Maybe you have to accept the certificate for all individual subdomains separately, because they are selfsigned in the demo setup.

### Create your own setup

To start, copy the folder `./config/demo/` to `./config/myserver`. 

In the file `./config/myserver/server.ini`, modify only the first word from `demo` to `myserver`.

At the last mandatory step, modify the file `./config/myserver/env.yml`. Change the dns name `server_domain` and the ip addresses for your production `production_ip` and staging (virtual machine) `staging_ip` environment. 

As an example you can use 192.168.0.50 for production and 192.168.1.50 for the staging system. This allows the skript to detect automatically if it is running on production or not.

Additionally you can comment out any line inside the file `./config/myserver/roles.yml`. They are examples of the demo setup and show how include or add additional features.

Now, run:

```bash
vagrant --config=myserver --os=suse up
```

to start a deployment on a staging virtual machine running suse. 

If you want to use fedora run:

```bash
vagrant --config=myserver --os=fedora up
```

In this way, you can also test configuration changes or new installed components before they are applied to your production system later.

How you [deploy on your production system](./Setup:-Deploy-on-production) and a [explanation about all config files and options inside your config folder](Config) are described separately.
