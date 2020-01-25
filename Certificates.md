## Add apache and openssl certificates to your deployment config

After the first deployment, initial apache and openssl certificates are created. 

To make them part of your deployment config, copy all files to your 'vault' folder by running the following commands on your deployed server.

```bash
# copied all certificate files to
# - 'config/myserver/vault_backup/easy-rsa/'
# - 'config/myserver/vault_backup/letsencrypt/'
# - 'config/myserver/vault_backup/openvpn/'
ansible-playbook -i config/myserver/server.ini utils/backup_certificates.yml

# copied all files to your vault folder.
mv config/myserver/vault_backup/* config/myserver/vault/
rmdir config/myserver/vault_backup/

# encrypts all new vault files
./vault.sh encrypt
```
 
