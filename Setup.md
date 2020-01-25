### How to start and create your own setup

To start, copy the folder `./config/demo/` to `./config/myserver`. 

In the file `./config/myserver/server.ini`, modify only the first word from `demo` to `myserver`.

At the last mandatory step, modify the file `./config/myserver/env.yml`. Change the dns name and the ip addresses for your production and staging (virtual machine) environment. 

As an example you can use 192.168.0.50 for production and 192.168.1.50 for the staging system. This allows the skript to detect automatically if it is running on production or not.

Now, run:

```bash
vagrant --config=myserver --os=suse up
```

to start a deployment on a staging virtual machine running suse.

How you [deploy on your production system](../wiki/Setup:-Deploy-on-production) and a explanation about all config files and options inside your config folder is described on separate topic pages.
