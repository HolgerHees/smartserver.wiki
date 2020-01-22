The motivation for this project comes from different experiences.

My smarthome server is based on a very complex setup which was which has developed over a long period of time. With hundred of configuration changes in a lot of different places and many different services. Currently I touched the configuration of more then 40 services or applications. To save my effort I made backups of my server ~ every 6 month. Sometime more, sometimes less frequently. So I had always a time gap where I made changes to my configuration which was not backuped. Also a backup does not help you where you want to start with a completely new installation. Maybe you want to start with a fresh (clean) installation or you want to try a different distribution.

Now  I had two crucial moments or situations where I was thinking that I have to change something.

One time was a broken hard drive and my backup was 6 month old. The second one was a unknown security hole in my nextcloud installation with the result that my server was infected with a bitcoin miner malware. Everything which was available from outside was protected with https and a strong password. Except one public url from nextcoud which was necessary for other nextcloud installations for their first contact to e.g. invite users etc. Also here, my backup was almost 6 month old.

However, in the first case, after I reinstalled the backup, I had to remember on all config changes during the last 6 month and that was really a lot. After the second situation where I had to do the same procedure again I decided against it.

I installed a fresh system and documented every single line of change I made on this system in a text file. My hope was to make it easy to reapply these config changes on other installations. Every time I made a backup, I marked the position in my documentation file where I made the backup, to remember after a backup restore which config changes I had to reapply.

This documentation already helps me a lot to get an overview about my changes, but still I had to reapply them manually in the case I have to make a new installation or to restore my backup. I was looking for something easier.

At some time a friend of me, who worked in this moment on some automation processes, told me something about [ansible](https://www.ansible.com/). He installed [vagrant](https://www.vagrantup.com/) and ansible on my laptop, checked out his example project and just called "vagrant up". Minutes later I had a virtual machine running with a lot of services installed by his example project. In this moment I realized that this was exactly I was looking for.

I got four five benefits from it.

1. I use ansible configurations (roles) as my documentation
2. I can apply this configurations to any system in a automated way
3. I can apply it to a staging system, running in a virtual machine, to test any changes before I apply them to my production system
4. I can apply it to a running system, to check the configuration after a system update
5. I can apply it to a fresh system installation, also if it is a different distribution.






After this file was getting longer and longer I was locking 





... work in progress