You have ran a few of the builds that have been published as branches, now you want to try you hand at creating a specific test so that you may later submit it for approval to be added to the respective branch you are working on. 

You know that you can access Jenkins on Port 8080 on the IP address you specified in the hosts.yml file. To create a job go through the follow process:

### Creating a Project:
1) Select "New Item" on the left of the Web GUI Dashboard.
2) Name the New Item and select FreeStyle project or copy one the existing projects to speed up the process.
![](https://www.m4kr.net/chrome_6Ggx3uklcS.png)
3) Modify the All sections that you may find applicable for you build. Currently the Sikulix API is called via a Shell script in the Build section. Here is an example snippet of the Bash script used to call a specific Sikulix Script you have already made:
```
export DISPLAY=:0
sudo cp /vagrant/Sikulix/deps/j* /vagrant
/usr/lib/jvm/java-11-openjdk-amd64/bin/java -jar /vagrant/sikulixapi.jar -r /vagrant/Domino-Notes/scripts/Ubuntu1804_DominoNotes9Bottle.sikuli
```
4) Ensure that you have xUnit Test Result reporting enabled by adding the *.xml patteren to the Post-Build Actions section on the General Tab.
5) Should your Sikulix Script reside in the correct path and ensuring all previous values are set appropriatley you should now be able to save the Project and see it on the Jenkins Dashboard. 
6) You can either choose to schedule the build or run this manually by selecting the respective Build Now Icon the page that shows your recently created job.


