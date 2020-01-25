## How to add a custom ansible role

First, a general documentation about ansible available is availible at [docs.ansible.com](https://docs.ansible.com/)

A good starting point to see how custom ansible roles are used is the `apache_proxy` [example](https://github.com/HolgerHees/smartserver/tree/master/config/demo/roles/apache_proxy) role. This role registers some apache proxy configurations to make external devices, like cameras, available behind a url path. Additionally is registers menu Entries for each device in the main WebUI.

But now, lets check which files are relevant for this custom role.

File               | Example   | Description
:------------------|:----------|:-----------
tasks/mail.yml     | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/tasks/main.yml) |
templates/etc/apache2/_.ansible.conf.d/proxy.conf | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/etc/apache2/_.ansible.conf.d/proxy.conf) |
templates/webui/proxy.js | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/webui/proxy.js) |
templates/webui/proxy.de.json | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/webui/proxy.de.json) |


work in progress ... 
