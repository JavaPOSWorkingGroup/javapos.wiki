This is a attempt to prepare a migration to the Java Module System (JMS). It is also an effort to get familiar with JMS and its challenges.
  
We will start with an analysis listing problems related to modularizing the JavaPOS source code for JMS followed by proposal how the problems may be solved and how to the design modules.
After that we will discuss backward compatibility issues if any and how to deal with them.

Based on that the first implementation attempt will be made checking whether the design approach fits the reality. New problems arising will be discussed here.  

# Analysis

The analysis is based on an AdoptOpenJDK distribution for Java 11.
```
denis@modula:~/javapos-jms$ apt show adoptopenjdk-11-hotspot
Package: adoptopenjdk-11-hotspot
Version: 11.0.5+10-2
Priority: extra
Section: java
Maintainer: AdoptOpenJDK
Installed-Size: 327 MB
Provides: java-compiler, java-sdk, java-sdk-headless, java10-sdk, java11-sdk, java2-sdk, java5-sdk, java6-sdk, [...]
Depends: ca-certificates, java-common, libasound2, libc6, libx11-6, libxext6, libxi6, libxrender1, libxtst6, zlib1g
Homepage: https://adoptopenjdk.net/
License: GPL-2.0+CE
Vendor: AdoptOpenJDK
Download-Size: 198 MB
APT-Manual-Installed: yes
APT-Sources: https://adoptopenjdk.jfrog.io/adoptopenjdk/deb xenial/main amd64 Packages
Description: OpenJDK Development Kit 11 (JDK) with Hotspot by AdoptOpenJDK
```
The analysis mainly utilizes the `jdeps` tool from the JDK: `alias jdeps='/usr/lib/jvm/adoptopenjdk-11-hotspot-amd64/bin/jdeps'`.

