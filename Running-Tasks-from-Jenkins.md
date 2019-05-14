So you have Vagrant up and running with the Branch that you want, added to hosts.yml file in root of the project. 

You should be able to access Jenkins from the IP address you specified in the hosts.yml, on port 8080. 

If a Branch was specified, the List of Jenkins Jobs will show on the Jenkins Dashboard. For example the Domino-Notes Installation page looks as such:

![Domino-Notes Jobs](https://www.m4kr.net/chrome_yC00cdmWby.png)

You can now run a build by selecting the Build Now Icon on the right.
![](https://github.com/prominic/domino4wine-Vagrant-SikuliX/blob/master/conf/wiki/images/BuildNow.png)

Please note these currently are required to run in logical order, IE:

1. Bottle Installation
2. Notes Installation
3. Notes Fix Pack Installation
4. Notes Hot Fix Installation
5. Administrator or Notes Launch and create a local user or attach to a roaming profile.
6. You may now launch any of the Applications: Notes Designer or Administrator to run more tests. 

You can view the console output of each job by selecting the build number next to the task and select Console Output:
![](https://github.com/prominic/domino4wine-Vagrant-SikuliX/blob/master/conf/wiki/images/ConsoleOutput.png)

A Successfully run build will show a Blue Icon like: ![](https://github.com/prominic/domino4wine-Vagrant-SikuliX/blob/master/conf/wiki/images/SucImage.png)