## Configuration & concept

To keep your deployment updated and synced with this project you should follow a few rule. 

The whole deployment is divided into a generic and a custom part. The generic part provides a basic installation with software which should be part of every smart home server and represents a good basis. See the [main features](Main-Features) to get an overview about it. 

It is not recommended to disabled any of them, but you are free to do it. In this case you have to handle all the dependency issues by your self. Any generic features can be disabled inside this file [server.yml](https://github.com/HolgerHees/smartserver/blob/master/server.yml).

The second part is the custom part inside the folder `./config/myserver` ([example](https://github.com/HolgerHees/smartserver/tree/master/config/demo)). Every file here is related to your environment and should be modified to your needs.

The folder contains the following files and directories

File               | Example   | Description
:------------------|:----------|:-----------
server.ini         | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/server.ini) | Initial config for ansible where the first word should match your config name
env.yml            | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/env.yml) | Base configuration like ip addresses, dns name, server name, language, geo location, timezone
roles.yml          | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles.yml) | File where you can enable/include custom features
roles              | [example](https://github.com/HolgerHees/smartserver/tree/master/config/demo/roles) | Folder where all your custom features are stored
roles/apache_proxy | [example](https://github.com/HolgerHees/smartserver/tree/master/config/demo/roles/apache_proxy) | Example feature which shows how to include external devices with apache proxies
vault              | [example](https://github.com/HolgerHees/smartserver/tree/master/config/demo/vault) | Folder which contains encrypted [vault files](./HowTo:-Usage-of-vault-sh)
vault/vault.yml    | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/vault/vault.yml) | Encrypted vault file with all used usernames and passwords
vault/easy-rsa     | | Encrypted easyras certificates for `openvpn_mobile`. To see how to create, check [how to create certificates](./HowTo:-Certificates). 
vault/letsencrypt  | | Encrypted letsencrypt certificates for `apache_ssl`. To see how to create, check [how to create certificates](./HowTo:-Certificates). 
vault/openvpn      | | Encrypted shared key for `openvpn_cloud`. To see how to create, check [how to create certificates](./HowTo:-Certificates). 



