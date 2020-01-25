### How to start and create your own setup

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
