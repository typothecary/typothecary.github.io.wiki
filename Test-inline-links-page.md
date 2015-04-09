## Contents
* Overview
* [Application links](#applicationlinks)
* [Jenkins Deployment](#jenkinsdeployment)
* [Jenkins Configuration and licensing](#jenkinsconfig)
* [Jenkins Architecture](#jenkinsarchitecture)
* [Jenkins monitoring](#jenkinsmonitoring)
* [Jenkins Dependencies](#jenkinsdependencies)
* [Jenkins Troubleshooting](#jenkinstroubleshooting)

## Overview

_From [wikipedia](http://en.wikipedia.org/wiki/Continuous_integration): Continuous integration (CI) is the practice, in software engineering, of merging all developer workspaces with a shared mainline several times a day_

Our current systems used for this are:
* Jenkins (aka Hudson [see note](#why2)) for Java applications. 
* Capistrano or a web-enabled variant called Webistrano for Ruby applications

Jenkins and Webistrano are part of [The Foundation (link tbd)](#) toolset. 

### github repos and more information 

* **[nature-ci](https://github.com/nature/nature-ci)** - a VM to help set up CI with Jenkins
* [**Jenkins documentation** at jenkins-ci.org](http://jenkins-ci.org/)


##<a name="applicationlinks">Application Links</a>

We have several ci servers:
* ```ci.nature.com``` (or) ```build.nature.com``` – shared Hudson server used by multiple teams. Tullio Coppotelli is the administrator. 
* ```ci-salt.nature.com``` – Jenkins server used by Foxtrot and Rialto project. No administrator. 
* ```ci.npd.nature.com```, ```ci2.npd.nature.com``` – Jenkins servers used by the Ruby and Front-End developers. ```ci.npd.nature.com``` is hosted on the ```npd-sandbox```, ```ci2.npd.nature.com``` is hosted on ```ci2.nature.com```. Administration is shared by the Web Applications team. Any changes or updates that might affect other people's work (reboot, library updates etc) are discussed on Campfire, Basecamp or in person amongst the team.


##<a name="jenkinsdeployment">Jenkins Deployment</a>

Deployment is merely placing ```hudson.war``` or ```jenkins.war``` files in a web container.
```/etc/httpd/conf.d/vhosts.conf``` defines redirections.

Note:
If checking disk space, look at ```/usr/local``` in the output of ```df -h```.

<table>
<tr>
<th>&nbsp;</th>
<th> ci.nature.com</th>
<th>ci-salt.nature.com</th>
<th>ci.npd.nature.com </th>
</tr>
<tr>
<th>hudson user home </th>
<td> /home/hudson </td>
<td> /home/hudson </td>
<td>&nbsp;</td>
</tr>
<tr>
<th>hudson work dir </th>
<td> /home/hudson/.hudson -&gt; /usr/local/.hudson (symlink) </td>
<td> /home/hudson/.jenkins -&gt; /usr/local/.jenkins (symlink) </td>
<td>&nbsp;</td>
</tr>
<tr>
<th>hudson jobs dir </th>
<td> /home/hudson/.hudson/jobs (/usr/local/.hudson/jobs) </td>
<td> /home/hudson/.jenkins/jobs (/usr/local/.jenkins/jobs) </td>
<td>&nbsp;</td>
</tr>
<tr><th>&nbsp;</th><th></th><th></th><th></th></tr>
<tr>
<th>hudson startup script </th>
<td> /etc/init.d/hudson -&gt; jetty-hudson (symlink) </td>
<td> /etc/init.d/hudson -&gt; jetty-hudson (symlink) </td>
<td>&nbsp;</td>
</tr>
<tr>
<th>hudson startstop command </th>
<td> sudo /etc/init.d/hudson startstop </td>
<td> sudo /etc/init.d/hudson startstop </td>
<td>&nbsp;</td>
</tr>
<tr><th>&nbsp;</th><th></th><th></th><th></th></tr>
<tr>
<th>hudson container </th>
<td> /usr/local/jetty-hudson </td>
<td> /usr/local/jetty-hudson </td>
<td>&nbsp;</td>
</tr>
<tr>
<th>hudson context file </th>
<td> /usr/local/jetty-hudson/contexts/hudson.xml </td>
<td> /usr/local/jetty-hudson/contexts/jenkins.xml </td>
<td>&nbsp;</td>
</tr>
<tr>
<th>hudson war file </th>
<td> /usr/local/jetty-hudson/webapps/hudson.war </td>
<td> /usr/local/jetty-hudson/webapps/jenkins.war </td>
<td>&nbsp;</td>
</tr>
</table>


##<a name="jenkinsconfig">Jenkins configuration and licensing</a>

All configuration is in form of xml files:

* xml files (plugins and Hudson/Jenkins configuration files) in Hudson/Jenkins work directory
* xml files of individual job in jobs directory

##<a name="jenkinsarchitecture">Jenkins Architecture</a>

n/a

##<a name="jenkinsmonitoring">Jenkins Monitoring</a>

These should return ```200 OK```

* http://ci.nature.com/hudson/api/json?tree=mode
* http://ci-salt.nature.com/jenkins/api/json?tree=mode
* http://ci.npd.nature.com/api/json?tree=mode

###Jenkins Essential Information

<table>
<th>ci.nature.com</th>
<th>ci-salt.nature.com</th>
<th>ci.npd.nature.com</th>
<tr><td>jetty 8080</td><td>jetty 8080</td><td>&nbsp;</td> </tr>
<tr><td>192.168.88.11</td><td>192.168.89.36</td><td>192.168.88.222</td> </tr>
</table>    
 

##<a name="jenkinsdependencies">Jenkins Dependencies</a>

The Java deployment pipeline depends on this application. 

##<a name="jenkinstroubleshooting">Jenkins Troubleshooting</a>

Most issues are related to **insufficient disk space** on the server. 

### <a name="jenkinssanitycheck">Jenkins Sanity check</a>

Check if jobs queue is not suspiciously big.

###<a name="jenkinschanges">Jenkins changes, maintenance and outages</a>

Hudson/Jenkins is managed via *Manage Hudson/Manage Jenkins* menu option.

Before restarting Hudson/Jenkins, do *Prepare for Shutdown* from *Manage Hudson/Manage Jenkins* menu.

---
<a name="why2"></a>
###Why two names?

Hudson was an open source project that was bought by Oracle Corporation. Disagreements arose. See [Hudson-Jenkins split](http://en.wikipedia.org/wiki/Hudson_(software)#Hudson.E2.80.93Jenkins_Split)

---
