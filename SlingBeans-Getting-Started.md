# Prerequisities
* AEM 6.1
* NetBeans 8.1

# Installation
* Dowload and install Maven (Net
* Download SlingBeans plugin
* Download WCM.IO Sightly plugin
* Install Maven 3.3 

# NetBeans configuration
* Select Maven 3.3 as external Maven
* Install AEM project archetype
* Install SlingBeans plugin
* Install WCM.IO Sightly plugin

# AEM configuration
* Go to crx-quickstart/bin/start
* Add debugging to server

`CQ_DEBUG_PORT=50505
CQ_JVM_OPTS="-Xdebug -Xnoagent -Xrunjdwp:transport=dt_socket,address=$CQ_DEBUG_PORT,server=y,suspend=n $CQ_JVM_OPTS"
`

# NetBeans sample project
* Create AEM Project, using New Project -> Maven -> AEM Project (in search box)


# Creating sample Maven project
