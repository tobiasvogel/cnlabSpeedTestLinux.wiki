# FAQ

**1. What does the Setup Script do?**

  The Setup Script carries out a number of different tasks:

1) Check required tools are present and usable on your System
2) Download the latest Mac-Version* from the official Download Site hosted at cnlab.
3) Extracts the HFS+-Volume from the Mac DMG-Image
4) Mounts the HFS+-Volume as a Loop-Device and copies the Mac OS ".app" over to your System
5) Grabs the platform-independent Java-files from the Mac ".app" and installs them in a nice "Linux-ish" way
6) Extracts and Converts the Mac Icon file to a ".png"-Icon usable by Linux
7) Generates a ".desktop"-File in order to start the SpeedTest App conveniently from your System Menu on Linux once the installation completed
8) Does some housekeeping by removing downloaded and temporary Data no longer needed

*"Why the Mac-Version?!" I hear you asking. The proprietary Windows PE-Installer Format makes it more difficult to extract the required Files than the Mac OS Disk Image, where the Files are stored unscrambled in the same Format as the would have when copied over to your HDD.


**2. What does the Launcher Script do?**

  The Launcher Script `cnlabSpeedTestLinux.sh` basically checks your System for a compatible (Preferrably Oracle) Java Runtime Environment as well as for the Presence of some basic System-Utilities required to make the SpeedTest work. Furthermore it assembles a Java Classpath that fits your installation and fires up the Java with the Options required to run the SpeedTest.

  As for the required System Utilities these are namely

  * mtr
  * ethtool
  * arp
  * whereis
  * ifconfig
  * iwconfig
  * lspci
  * ping
  * ping6
  * nslookup 

**3. Why do I need to run the Launcher using Root privileges?**

  Short answer: you don't need to!

  The longer answer is that different Linux Distributions require different security permissions to execute System- and Network-Utilities and owed to this circumstance the initial quick goal was to make the Wrapper Scripts as portable as possible.
I completely agree this solution is somewhat ugly and it should not take too much effort to make the SpeedCheck run as unprivileged user. Mainly three aspects have to be taken into consideration:
1) Check and adjust the user `$PATH`-Variable in order for an unprivileged user to be able to run System Utilities
2) Check which of the hardware-related tools might need be granted a SUID-Bit in order to work properly
3) Check group memberships of the users that are supposed to run the SpeedCheck.

**4. What about running cnlabSpeedTest on a Raspberry Pi?**

  _In theory_, any Java Application running on Linux should also run on a Raspberry Pi, as long as a suitable Java Runtime Environment (JRE) or a Java Development Kit (JDK) is installed. The cnlabSpeedTest performs really well using the Oracle JRE/JDK 8.

  *However* the critical part is the Graphical User Interface (GUI). Just as many other Java Applications out there, cnlabSpeedTest is making use of the JavaFX Framework.
 While there are currently a couple of promising efforts out there to make a slimmed down Version of JavaFX available for Embedded ARM Computers such as the Raspberry Pi, I have not come across a Version that would let you flawlessly run cnlabSpeedTest on a Raspberry Pi at this time.

On the other Hand I haven't invested much time in trying to run cnlabSpeedTest on a Raspberry Pi whatsoever, so if someone would like to dig into this topic deeper I would be happy to help.
  As a good starting point one might want to try the [Nightly Builds](http://chriswhocodes.com/) of OpenJFX by [@chriswhocodes](https://twitter.com/chriswhocodes)
  Another approach worth trying could be using one of the JavaFX ports from [Gluon](http://gluonhq.com/gluon-supports-javafx-embedded-binary-builds-now-available/) or from the [JavaFX Ports Bitbucket Repository](https://bitbucket.org/javafxports/arm/downloads/) 

## Troubleshooting

--- TBD ---