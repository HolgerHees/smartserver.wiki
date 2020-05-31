## Keys and certificates

### Enable letsencrypt

... coming soon

### Backup created keys

After the first deployment, initial openvpn and wireguard keys are created. 

To make them part of your deployment config, copy all files to your 'vault' folder by running the following commands on your deployed server.

```bash
# copied all certificate files to
# - 'config/myserver/vault_backup/easy-rsa/'
# - 'config/myserver/vault_backup/openvpn/'
# - 'config/myserver/vault_backup/wireguard_mobile/'
# - 'config/myserver/vault_backup/wireguard_cloud/'
ansible-playbook -i config/myserver/server.ini utils/backup_keys.yml

# copied all files to your vault folder.
mv config/myserver/vault_backup/* config/myserver/vault/
rmdir config/myserver/vault_backup/

# encrypts all new vault files
./vault.sh encrypt
```
 
