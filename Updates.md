## Needed config modifications

You need to apply some changes to your configs if you pull and update your repository after the following dates

### 2020.05.31

After some cleanups, you can remove the following line in file `env.yml`
```
public_server_domain: "public.{{server_domain}}"
```

Double check that you are not using it in your `vault.yml` file.

### 2020.05.30

After letsencrypt is automated, you have to add an additional variable.

In the file `vault.yml` add the following lines
```
# selfsigned, letsencrypt
vault_ssl_certificate: "selfsigned"
```

### 2020.05.25

As the smtp server is now running in a container you have to remove the host based setup.

On suse run
```
zypper rm  postfix cyrus-sasl cyrus-sasl-plain
```

On fedora run
```
yum remove postfix cyrus-sasl cyrus-sasl-plain
```

### 2020.05.19

As the dns server and samba are now running in a container you have to remove the host based setup.

On suse run
```
zypper rm bind yast2-dns-server samba
```

On fedora run
```
yum remove bind samba
```

### 2020.04.24

After a lot of cleanups, refactorings and simplifications, some variables are renamed, added or removed.

In the file `env.yml` add the following lines
```

public_server_domain:             "public.{{server_domain}}" # should be reachable from outside. e.g. (your dyndns domain)
```

In the file `vault.yml` add the following lines
```
# used in generic optional role 'wireguard_mobile'
vault_wireguard_mobile_internal_port: "51820" # the port, used on your server
vault_wireguard_mobile_public_port: "51820" # the public port, reachable from outside. (e.g. forwarded port on your dsl router)

# used in generic optional role 'openvpn_mobile'
```

In the file `vault.yml` remove the following lines, because the options are obsolete and not used anymore.
```
vault_vpn_mobile_public_domain: "public.{{server_domain}}"
```
and
```
vault_server_alexa_domain: "public.{{server_domain}}"
``` 
