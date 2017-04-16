## JDK indstall

## JDK uninstall 
ref [orical unstall jdk](https://www.java.com/en/download/help/mac_uninstall_java.xml)
### remove system info 
````
sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin 
sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefPane 
sudo rm -fr ~/Library/Application\ Support/Java
````
Do not attempt to uninstall Java by removing the Java tools from /usr/bin. This directory is part of the system software and any changes will be reset by Apple the next time you perform an update of the OS. 
### remove jdk files 
optional, you can remove the useless java version. 
under "/Library/Java/JavaVirtualMachines"
remove jdk folders
````
    rm -rf jdk1.8.*
````