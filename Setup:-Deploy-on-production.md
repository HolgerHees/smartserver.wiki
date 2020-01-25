## Use ansible to deploy on your production system

You can also use the contained ansible files directly.

```bash
# deploys everything
ansible-playbook -i config/demo/server.ini --ask-vault-pass server.yml

# deploys everything except vault depending tasks
ansible-playbook -i config/demo/server.ini server.yml

# deploy only nextcloud
ansible-playbook -i config/demo/server.ini --tags "nextcloud" --ask-vault-pass server.yml

# deploy only nextcloud without vault depending tasks
ansible-playbook -i config/demo/server.ini --tags "nextcloud" server.yml
```
 
