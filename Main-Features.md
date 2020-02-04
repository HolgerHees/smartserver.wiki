## Overview about main features

- [VPN based private cloud between 2 identical smart servers](#vpn-based-private-cloud-between-2-identical-smart-servers)
- [Central logging with fluentd, elasticsearch, kibana and elastalert](#central-logging-with-fluentd-elasticsearch-kibana-and-elastalert)
- [Servermonitoring with netdata](#servermonitoring-with-netdata)
- [Grafana and InfluxDB for visualisation](#grafana-and-influxdb-for-visualisation)
- [OpenHAB as a central smarthome broker](#openhab-as-a-central-smarthome-broker)
- [Nextcloud for your content cloud](#nextcloud-for-your-content-cloud)
- [Containerized environment](#containerized-environment)
- [Seamless DNS resolving between public VPN and private WLAN](#seamless-dns-resolving-between-public-vpn-and-private-wlan)
- [Main responsive WebUI](#main-responsive-webui)
- [Different authentication methods](#different-authentication-methods)
- [Helper script](#Helper-script)
- [Use case of everything](#Use-case-of-everything)

### VPN based private cloud between 2 identical smart servers
This vpn is a connection between my server and a similar server from a friend. Each of us is providing backup space for the other one. This is used for an additional userdata backup, spatially separated and encrypted with my other project [cloudsync](https://github.com/HolgerHees/cloudsync) (is also part of this deployment). The first userdata "backup" of my raid setup.

### Central logging with fluentd, elasticsearch, kibana and elastalert
It was always annoying to check 20 different log files to verify if everything is running fine. Also the fact that you have to check everything manually and that you have to login to the server. Sometimes I was not aware that there is a different specific logfile for a service, so I just missed errors or warnings.

The central logging setup is a way to solve all of that problems. 

1. [fluentd](https://www.fluentd.org/) is collecting all log messages and convert it to a generic format. For every deployed service I wrote a config to explain fluentd where and how to read this log messages. At the end fluentd is storing it inside elasticsearch to make it available in a central datastore.

2. [elasticsearch](https://www.elastic.co/products/elasticsearch) is used, as I mentioned, as a central datastore for all log messages. A cleanup job is deleting messages older then 14 days to limit the amount of used disk space. Additionally it provides a REST api which makes it possible to query your log files from any custom service like I do inside openhab.

3. [elastalert](https://github.com/Yelp/elastalert) is used as a notification service. It is running as a cron job and is checking every minute for new log messages with the log level ERROR or WARN. If it finds some, it will send an alert email. Maybe later it will be replaced by the alerting system provided by the [opendistro elasticsearch](https://opendistro.github.io/for-elasticsearch/) distribution. Currently this alerting system is not able to send mails.

4. [kibana](https://www.elastic.co/products/kibana) is used as the visualization part, to make it possible to check your logs in a comfortable way. You can also search for specific messages or export them.

### Servermonitoring with netdata
For the server monitoring [netdata](https://www.netdata.cloud/) is used. It is a perfect fit for a server deployment like this. It runs more or less out of the box. Just minor configuration changes are needed. It measures more then 2000 metrics every second in a very lightweight way. It provides a very nice interface to visualize. It provides an build in alarm system. It stores selected data in influxdb to make it usable by other services. And it provides an API endpoint to read the alarm values to integrate it e.g. in the main webui or in openhab.

### Grafana and InfluxDB for visualisation
[grafana](https://grafana.com/) is use together with [influxdb](https://www.influxdata.com/products/influxdb-overview/) as a central chart/diagram service. Its visualizing values from netdata and all values from openhab in a beautiful way. Later this diagrams are integrated in openhab.

### OpenHAB as a central smarthome broker
[openhab](https://www.openhab.org/) is used as the main system to provide everything which makes a smarthome smart. It provides hundreds of plugins(bindings) to connect nearly everything and makes it available to a very powerful rule system to control them. Additionally it provides several UI's like a webui, a tablet optimized web ui and a android and ios app. I provided some examples on my smarthome website [http://www.intranet-of-things.com/smarthome/infrastructure/control/phone/](http://www.intranet-of-things.com/smarthome/infrastructure/control/phone/)

### Nextcloud for your content cloud
For the place where you can store all your files and photos, including autoupload from your phone, [nextcloud](https://nextcloud.com/) is used. But for me, the much more important features are the newsreader and the password manager.

The [newsreader](https://apps.nextcloud.com/apps/news) is fetching a lot of different rss feeds and makes them available for reading in a webui or on my phone and tablet. If I read an article it is marked as read and synchronized with all other devices where I can continue to read, like at home in the morning on my tablet and later in the train on my phone.

The [password manager](https://apps.nextcloud.com/apps/keeweb) is based on encrypted keepass files and provides a web ui to maintain it. As the data are stored in a keepass file, you can also use a lot of apps to open and maintain it on your phone (including autofill on android)

### Containerized environment
A lot of services, currently apache, elasticsearch, grafana, influxdb, kibana, mariadb (mysql), mosquitto, redis and vsftp, are running as containers. 

There are 2 main reasons for it. The first one is the much easier configuration and deployment. You must not take care about any distribution specific behavior. All container images are running unchanged on any linux distribution. The second reason is the security aspect. Specially for the ftp server which are needed by some outdoor cameras to upload their images.

All container images are either direct images from official docker hub repositories or are created during the deployment where the Dockerfile is using an official image. Means there is no image used from any untrusted source.

### Seamless DNS resolving between public VPN and private WLAN
After the security hole in nextcloud, I decided to close all public ports. The only way to reach the system from outside is through a vpn connection. 

The typical way is then to route all traffic through this vpn and your dns server will resolve the server name to a private ip. The disadvance of that way is that it will slow down the normal traffic on your phone too.

I choosed a different way. If you are connected with your vpn all traffic is still routed in a normal way. So no traffic will be routed through your vpn. Now the server name is registered on a public dns server and is always resolving to 127.0.0.1. So if any apps or the browser wants to talk to your server, they will talk to the vpn endpoint and indirect with your server without slowing down the normal traffic.

If you are at home in your private wlan, the servername will be resolved by your private dns server (which is part of this deployment) and resolve directly to the private ip address in your network. Means, also here is no performance loss.

With this way, you can use all apps (openhab, nextcloud, news reader, camera viewer, keepass etc.) from everywhere, regardless if you are at home or away. The only thing you have to do, if you are away, is clicking on a openvpn button before you use the app. In your private network at home they work without the need of pressing the vpn button first.

### Main responsive WebUI
The WebUI is a web application where all services with an web interface are embedded.

Each service which provides a web interface (like nextcloud, openhab, kibana and a lot more) are registering their self, as part of the deployment with a simple ansible task, to the apache web server to setup a proxy. This can be configured either as a subdomain or a path prefix. Additionally, each ansible role can register again, with a simple ansible task, a menu entry to the WebUI. This means, you can create your custom roles and register a subdomain or path prefix together with a menu entry to make it available in the WebUI. Each registered subdomain has also automatically all available authentication methods enabled.

The WebUI is fully response. It works seamless on desktop, tablet and mobile phones. Just resize the browser window on your desktop to see how it works. The compressed downloaded data size is less then 30kb without the background image. It does not depend on any external framework like jquery. So it is fast on slow connections like on a mobile phone too. It is also fully internationalized. You can provide different language files to translate it in the language of your choice.

Responsive desktop layout  |  Responsive mobile layout
:-------------------------:|:-------------------------:
![Desktop](img/desktop_small.jpg "Responsive desktop layout") | ![Phone 1](img/phone_small.gif "Responsive phone layout")

Another tiny feature is the background image downloader. It is running as a cron job and is fetching the picture of the day from bing.com every night and provides it as your background image with a explaination title what you see. It is stored in 2 different resolutions. One for desktop and one for mobile. So every morning you are greeted with a new, beautiful impression.

### Different Authentication methods
To login into the WebUI, you can choose between 3 different authentication methods.

1. OpenID Connect with e.g. google or any other OpenID connect provider
2. A form based authentication based on apache form_sessions
3. And for apps, which does not support the first 2 variants, BasicAuth is included too.

In the demo deployment, only form auth and basic auth is available. For the openid connect based variant you have to create an account and register your application as an allowed client yourself. The default authentication method is form auth. If you want to force basic auth, just prefix the domain name with "ba." or any subdomain with "ba-".

If you configure openid connect propperly. Then this is the default authentication method. To force form auth, prefix the domain name with "fa." or any subdomain with "fa-". Forcing basic auth works here in the same way too.

### Helper script
There are also some helper scripts to provide additional functionalities like

- a service check script to verify that all needed services are running and no one died
- a script to check netdata for any alert and inform openhab about it
- the picture of the day image fetcher, from bing.com, for the webui

### Use case of everything
To see how everything is used in a real scenario, check my web page

[http://www.intranet-of-things.com/](http://www.intranet-of-things.com/)
