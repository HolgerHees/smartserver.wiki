## Check for available software updates

The operating system has its own update check. You can call "zypper dup" on suse or "dnf upgrade" on fedora.

But whats happen with docker containers and installed software from github repositories.

The problem with docker containers could be solved by using always the latest images and call "docker pull" from time to time. This gives you always the latest version but at the same time not much control about the version you want to install.

For github there is no solution so far.

Thats why I wrote a small tool called "update watcher" where all docker and github deployment roles are registering their self. The tool is running as a cron job every night and is checking docker and github projects for available updates. You get a email notification and a web ui where you can check which versions are available. You can click on the available versions to see changelogs and release notes to decide if you want this update.







 
