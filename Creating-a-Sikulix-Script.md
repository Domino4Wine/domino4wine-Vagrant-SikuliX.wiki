So you have the Vagrant VM up, and you want to run a few tests with Sikulix by itself or in conjunction with Jenkins. 

If you are wanting to submit this Sikulix script to the branch to share this with the rest of the community, ensure that you have selected the appropriate branch in the hosts.yml or if you are starting a new branch create a new git branch and name it respective to your project. 

If you are working with an existing branch, Open the Sikulix IDE by clicking on the Desktop Icon in the VM. If you did not specify to use a GUI then you may need to open the Virtualbox GUI and show the VM, you may also use RDP to connect to the server via the IP set in the hosts.yml file. Once you login into the VM/bring to it to the fore, you will Icon.

You should now be able to see the Sikulix IDE, I would take a few moments to open the other scripts in the branch so that you can see the syntax and structure. The files are stored inside a folder with a .sikuli appended to it. This will contain the images and the python script that run the Sikulix IDE/API. 

Once the Sikulix IDE is up and running, you've added your screen shots and logic, find the project in /vagrant/yourbranch/ and save it.

We recommend that you include a few dependencies:

```
import os.path
import re
import sys
import time
import traceback
import unittest
import unittest.util
from xml.sax.saxutils import escape
```

If you are using Jenkins ensure you are setting up the classes that reference XMLRunner and the junit reporting features. 

[Example Script](https://atlanta.m4kr.net:442/Ubuntu1804_DominoNotes9Bottle.sikuli/Ubuntu1804_DominoNotes9Bottle.html)