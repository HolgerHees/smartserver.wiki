## Cloud configuration

Currently there are two cloud solutions available. The first one is based on wireguard and the second deprecated one is based on openvpn.

### Wireguard

Wirguard cloud is more flexible then the old openvpn based cloud. Instead of just connecting 2 endpoints it supports a vpn mesh with unlimited amount of endpoints. Additionally it includes an nfs server which exports a folder for each endpoint. That means that each mesh endpoint has a storage on each other mesh endpoint available that could be used e.g. for your backups.

The configuration is based on the variable `vault_cloud_vpn_networks` which can be found in file [vault.yml](https://github.com/HolgerHees/smartserver/blob/master/config/demo/vault/vault.yml)

### OpenVPN (deprecated)

OpenVPN based cloud supports only 2 endpoints and also the configuration is much more complicated. To configure this cloud type check all variables starting with `vault_vpn_cloud*` in file [vault.yml](https://github.com/HolgerHees/smartserver/blob/master/config/demo/vault/vault.yml)

