### VPN based private cloud between 2 identical smart servers
This vpn is a connection between my server and a similar server from a friend. Each of us is providing backup space for the other one. This is used for an additional userdata backup, spatially separated and encrypted with my other project [cloudsync](https://github.com/HolgerHees/cloudsync) (is also part of this deployment). The first userdata "backup" of my raid setup.

### Central logging with fluentd, elasticsearch, kibana and elastalert
It was always annoying to check 20 different log files to verify if everything is running fine. Also the fact that you have to check everything manually and that you have to login to the server. Sometimes I was not aware that there is a different specific logfile for a service, so I just missed errors or warnings.

The central logging setup is a way to solve all of that problems. 

1. [fluentd](https://www.fluentd.org/) is collecting all log messages and convert it to a generic format. For every deployed service I wrote a config to explain fluentd where and how to read this log messages. At the end fluentd is storing it inside [elasticsearch](https://www.elastic.co/) to make it available in a central datastore.

work in progress ...

### Servermonitoring with netdata

### Grafana and InfluxDB for visualisation

### OpenHAB as a central smarthome broker

### Nextcloud for your content cloud

### Containerized environment

### Seamless DNS resolving between public VPN and private WLAN to connect your mobile apps (openhab, nextcloud, news reader, camera viewer, keepass etc.) from everywhere, regardless if you are at home or away

### Different Authentication methods like OpenID Connect, Form Base Auth or Basic Auth

### Main responsive WebUI which makes everything available in one place

### Helper script

- service check
- netdata error check
...