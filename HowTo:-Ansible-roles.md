## How to add a custom ansible role

First, a general documentation about ansible is availible at [docs.ansible.com](https://docs.ansible.com/)

A good starting point to see how custom ansible roles are used is the `apache_proxy` [example](https://github.com/HolgerHees/smartserver/tree/master/config/demo/roles/apache_proxy) role. 

This role registers some apache proxy configurations to make external devices, like cameras, available behind a url path. Additionally it registers several menu entries for each device in the main WebUI.

But now, lets check which files are relevant for this custom role.

File               | Example   | Description
:------------------|:----------|:-----------
tasks/mail.yml     | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/tasks/main.yml) | Main ansible role which defines the tasks needed to install this feature
templates          |           | Folder which contains all additional files like images, configs etc. They are referenced/copied by the ansible tasks defined in the main.yml file.
templates/etc/apache2/_.ansible.conf.d/proxy.conf | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/etc/apache2/_.ansible.conf.d/proxy.conf) | Apache config with proxy definitions which is copied by one of the steps 
templates/webui/proxy.js | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/webui/proxy.js) | Javascript file which creates the menu entries. To know more about it, check [How to register a menu entry in the webui]()
templates/webui/proxy.de.json | [example](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles/apache_proxy/templates/webui/proxy.de.json) | Translations which are used for the menu entries

Finally, the role must be loaded in the file `config/myserver/roles.yml` [example (last line)](https://github.com/HolgerHees/smartserver/blob/master/config/demo/roles.yml).

work in progress ...
