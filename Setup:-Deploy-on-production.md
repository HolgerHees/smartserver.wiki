## Use ansible to deploy on your production system

The [initial described deployment](Setup) is a staging deployment which runs in a virtual machine. 

If you want to apply it to your production system, you have to do the following steps.

1. Install git and ansible on your production system
2. Clone this deployment project
3. Copy your configuration folder into `<projectfolder>/config/myserver/`
4. Configure your network with the same ip as defined in `<projectfolder>/config/myserver/env.yml` for the key `production_ip`
5. Mount the partitions from the [partition setup](./Setup:-Partitions). It is optional but recommended. If they not exists, `/dataDisk` and `/dataRaid` are created as normal folders.
6. On Fedora, one additional step is needed. For details check [additional needed step on fedora](#additional-step-on-fedora)
7. To start the deployment, run

```bash
sudo ansible-playbook -i config/myserver/server.ini server.yml
```

It will detect that it runs on a production system and installs services from this setup if necessary.

If you use an [encrypted vault folder](Usage-of-vault-sh), you have to run:
 
```bash
sudo ansible-playbook -i config/myserver/server.ini --ask-vault-pass server.yml
```

If you want to apply only some ansible roles, you can restrict them by using the `--tags` parameter. e.g. to apply only the `nextcloud` role, run:

```bash
sudo ansible-playbook -i config/myserver/server.ini --tags "nextcloud" --ask-vault-pass server.yml
```

The differences between the staging and the production setup are explained [here](./Setup:-Differences-between-staging-and-production)

### Additional step on fedora

On fedora an additional step is needed before you can start. You have to activate cgroups in version 1 to get docker working properly. To do that just run

```bash
sudo ansible-playbook -i config/myserver/server.ini utils/fedora.yml
```

this applies the needed changes and reboots the system. After a successful reboot you can continue with the deployment.
