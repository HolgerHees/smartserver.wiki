## Create your own setup

To start, copy the folder `./config/demo/` to `./config/<myserver>` where `<myserver>` is the name of your new setup.

Make the following mandatory changes to your new setup.

1. In the file `./config/<myserver>/server.ini`, modify only the first word from `demo` to `<myserver>`.
2. Setup your network in the file `./config/<myserver>/env.yml`
    1. the domain name `server_domain` like smartserver.test
    2. the ip address `production_ip` for your production environment
    3. the ip address `staging_ip` for your staging environment. 
3. Change `config/demo/roles/apache_proxy` to `config/<myserver>/roles/apache_proxy` in the file `./config/<myserver>/roles.yml`

Different IP configurations for your staging (test) and production environment are needed to detect if we are running on production or not.

Additionally you can comment out any line inside the file `./config/<myserver>/roles.yml`. They are examples of the demo setup and show how include or add additional features.

### Deploy inside a virtual machine using vagrant

To deploy a staging setup inside a virtual machine, run:

```bash
vagrant --config=<myserver> --os=suse up
```

If you want to use fedora run:

```bash
vagrant --config=<myserver> --os=fedora up
```

### Deploy using ansible directly

If you use hyper-v instead of virtualbox, you want to deploy with ansible directly or you want to deploy your production setup, follow [how to deploy with ansible](./Setup:-Deploy-with-ansible).
