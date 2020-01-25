## How to register a menu entry in the webui

The structure of a menu entry is Group / Sub Group / Menu Entry & Menu Info

![Menu Entry](img/menu_entry.jpeg "Menu Entry")

Ansible task definition

```
- name: register webui
  vars:
    name: "myfeature"
    js_file: "templates/webui/myfeature.js"
    i18n_files: [ { language: "de", file: "templates/webui/myfeature.de.json" } ]
  import_tasks: roles/apache_webui/tasks/add_webui.yml
```

Javascript `templates/webui/myfeature.js` to add a menu entry to an already existing sub group 

```
var subGroup = mx.Menu.getMainGroup('administration').getSubGroup('devices');
subGroup.addUrl(100, 'url', '/myfeature/', '{i18n_MyFeatureTitle}', '{i18n_MyFeatureInfo}', false);

```

Translation file `templates/webui/myfeature.de.json` used by this menu entry

```
{
  "administration_devices": {
    "MyFeatureTitle": "My feature",
    "MyFeatureInfo": "This is my first feature"
  }
}

```

work in progress ...
