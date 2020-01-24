Copy `./config/demo/` to `./config/myserver` and modify all included files to your needs. 

* In the `server.ini` file, you should modify only the hostname from `demo` to `myserver`

* In the `env.yml` file you can specify the dns name, and main ip's for production and development setup. This allows the deployment skript to detect automatically if it is running on production or not.

* The `vault` folder contains all files which are encrypted by using the cmd `./vault.sh`

  * The `vault/vault.yml` contains mainly usernames, passwords and secret id's

  * Later, the `vault` folder will contain also certificates.
  
Now, run:

```bash
vagrant --config=myserver --os=suse up
```
