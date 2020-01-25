## Use ansible to deploy on your production system

The [initial described deployment](Setup) is a staging deployment which runs in a virtual machine. 

If you want to apply it to your production system, you have to do the following steps.

1. Configure your network with the same ip as defined in `./config/myserver/env.yml` for the key `production_ip`
2. Mount the partitions from the [partition setup](../wiki/Setup:-Partitions). It is optional but recommended. If they not exists, `/dataDisk` and `/dataRaid` are created as normal folders.
3. Install ansible
4. Clone this project and run from inside this folder

```bash
ansible-playbook -i config/myserver/server.ini server.yml
```

It will detect that it runs on a production system and installs services from this setup if necessary.

If you use an [encrypted vault folder](Usage-of-vault-sh), you have to run:
 
```bash
ansible-playbook -i config/myserver/server.ini --ask-vault-pass server.yml
```

If you want to apply only some ansible roles, you can restrict them by using the `--tags` parameter. e.g. to apply only the `nextcloud` role, run:

```bash
ansible-playbook -i config/myserver/server.ini --tags "nextcloud" --ask-vault-pass server.yml
```

The differences between the staging and the production setup are explained [here](../wiki/Setup:-Differences-between-staging-and-production)
