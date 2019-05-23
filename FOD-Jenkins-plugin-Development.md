## Prerequirements

1. jdk 8 -> https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## Development Process

1. Install jenkins locally -> https://jenkins.io/download/

   Once installed, run with below command

   Default Port 8080 -> ```java -jar jenkins.war```

   Custom Port ->  ```java -jar jenkins.war --httpPort=8082```

2. Clone the plugin source code in [fod-dev repo](https://github.com/fod-dev/fortify-on-demand-uploader-plugin) (it is a fork of the official Jenkins Plugin repo)

3. Do local development -> make changes to plugin code, build plugin, test by manually installing in local jenkins

4. Once all testing is complete and plugin is good to release, submit a pull request to merge changes from the fod forked repo  to the official Jenkins Repo located at https://github.com/jenkinsci/fortify-on-demand-uploader-plugin

## Local Development Details

1. The plugin is written in Java and is built and deployed using Maven. Use console or any IDE that can import maven projects (IntelliJ Idea, Visual Studio Code, Netbeans). maven package step generates *.hpi which is the plugin that can be installed

2. There are two styles of Jenkins Plugins - FreeStyle, Pipeline (which can be scripted or declarative)

3. FOD supports both. So any changes will need to support both unless explicitly specified

4. Any class that extends Recorder and implements SimpleBuildStep is a FreeStyle plugin

   Any class that extends Step and implements SimpleBuildStep is a Pipeline plugin

5. config.jelly is what provides the UI rendering for the plugins in Jenkins interface
Any Java IDE that supports Maven can be used to develop the plugin.
The source code is located here:

6. For pipeline plugin support etc, local Jenkins install will need pipeline plugin itself to be installed first. 
   
   This requires setting proxy in the local Jenkin's website or else it won't be able to fetch available plugins

   Once the required plugins are installed, remove the proxy setting so that the FOD plugins can access the FODApi service running 
   locally

7. Always restart Jenkins website after any changes -> uninstalling a plugin, reinstalling a plugin

8. DO NOT REMOVE unused methods in plugin classes. Many of them are called by convention by the plugin framework.

   For example, any parameter of a plugin needs a getter and setter named with a get/set prefix added to the camel-cased property name

## Deployment

Jenkins plugins are deployed to an artifact repository here:

https://repo.jenkins-ci.org

where they can be downloaded by anyone.

Here is a summary of how to deploy:

https://jenkins.io/doc/developer/publishing/releasing/

Deployment requires access to the GitHub source code and Jenkins artifact repositories. You must have SSH authentication set up for the GitHub repository. See 
https://help.github.com/en/articles/connecting-to-github-with-ssh 
for instructions on how to set up ssh for git.

Steps:

1. Start ssh-agent :   eval $(ssh-agent -s) in Git-Bash shell
1. Add key to agent:   ssh-add ~/.ssh/id_rsa
1. Passphrase will be requested 
1. Test SSH connection   ssh -T git@github.com
1. If agent has been configured properly it will NOT prompt for passphrase and just tell you 
 "Hi username! You've successfully authenticated, but GitHub does not provide shell access."
1. Create settings.xml file in C:\Users\yourname\.m2\ directory with username and password of your jenkins artifactory account (see below)
1. Run mvn release:prepare release:perform -X in directory of plugin  

Example settings.xml:


```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                       http://maven.apache.org/xsd/settings-1.0.0.xsd">
   <servers>
     <server>
       <id>maven.jenkins-ci.org</id> 
       <username>your_user_name_here</username>
       <password>your_encrypted_password_here</password>
     </server>
   </servers>
</settings>
```




