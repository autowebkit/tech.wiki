I just find a problem that on my mac + IDEA 2017

## env : 
OS : Mac 10.12.4
java : 1.8.0_102
IDEA : 2017.1 

## description 
when I run a app in idea, it will shows the warning like 
````
objc[1574]: Class JavaLaunchHelper is implemented in both /Library/Java/JavaVirtualMachines/jdk1.8.0_102.jdk/Contents/Home/bin/java (0x1002654c0) and /Library/Java/JavaVirtualMachines/jdk1.8.0_102.jdk/Contents/Home/jre/lib/libinstrument.dylib (0x10032d4e0). One of the two will be used. Which one is undefined.

````

## suggestions

Just find some clues from google, it is a jdk harmless bug, and you can fixed by update jdk to 1.8.152

ref 

http://stackoverflow.com/questions/43003012/objc3648-class-javalaunchhelper-is-implemented-in-both


