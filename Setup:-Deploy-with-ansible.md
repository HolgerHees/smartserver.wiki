## Use ansible to deploy your setup

The [initial described deployment](Setup) is a staging deployment using vagrant, which runs inside a virtual machine. 

If you want to use ansible directly or to deploy on your production system, you have to do the following steps.

1. Install [opensuse 15.3](https://software.opensuse.org/distributions/leap/) or [fedora 31](https://getfedora.org/de/server/download/) 
2. Install git and ansible
   1. On opensuse run ```sudo zypper install git python3-netaddr```
   2. On fedora run ```sudo yum install git python python3-netaddr```
   3. On both systems run ```pip install ansible==2.10.7```
3. Clone this deployment project by running ```git clone https://github.com/HolgerHees/smartserver.git```
4. Type ```cd smartserver``` to change into the `<projectfolder>`
5. Copy your configuration folder into `<projectfolder>/config/<myserver>`, where `<myserver>` is the name used in `<projectfolder>/config/<myserver>/server.ini`. You can use rsync on linux or [winscp](https://winscp.net/eng/download.php) on windows to copy this folder.
6. Configure your network with the same ip as defined in `<projectfolder>/config/<myserver>/env.yml` for the key `production_ip` or `staging_ip`
   1. On opensuse run ```sudo yast lan```
   2. On fedora open ```https://<fedora_server_ip>:9090/``` inside your web browser
7. [OPTIONAL] Mount the partitions from the [partition setup](./Setup:-Partitions). If they not exists, `/dataDisk` and `/dataRaid` are created as normal folders.
8. On Fedora, one additional step is needed. For details check [additional needed step on fedora](#additional-step-on-fedora)
9. To start the deployment, run

```bash
sudo ansible-playbook -i config/<myserver>/server.ini server.yml
```

It will detect that it runs on a production system and installs services from this setup if necessary.

If you use an [encrypted vault folder](Usage-of-vault-sh), you have to run:
 
```bash
sudo ansible-playbook -i config/<myserver>/server.ini --ask-vault-pass server.yml
```

If you want to apply only some ansible roles, you can restrict them by using the `--tags` parameter. e.g. to apply only the `nextcloud` role, run:

```bash
sudo ansible-playbook -i config/<myserver>/server.ini --tags "nextcloud" --ask-vault-pass server.yml
```

The differences between the staging and the production setup are explained [here](./Setup:-Differences-between-staging-and-production)

### Additional step on fedora

On fedora an additional step is needed before you can start. You have to activate cgroups in version 1 to get docker working properly. To do that just run

```bash
sudo ansible-playbook -i config/<myserver>/server.ini utils/fedora.yml
```

this applies the needed changes and reboots the system. After a successful reboot you can continue with the deployment.
