# How to install Java

## Debian-based
Examples: Debian, Ubuntu, Mint, Kubuntu, Rasberry Pi OS

Open the app called "Terminal" or "Command Line". Type this command and press Enter. `sudo apt-get install openjdk-11-jre` and enter your password when prompted.

## RPM-based
Examples: Red Hat, CentOS, Fedora, openSUSE

Open the app called "Terminal" or "Command Line". Type this command and press Enter. `sudo yum install java-11-openjdk-devel` and enter your password when prompted.

## Pacman-based
Examples: Arch

Open the app called "Terminal" or "Command Line". Type this command and press Enter. `sudo pacman -Syu jre11-openjdk` and enter your password when prompted.

## Gentoo-based
Examples: Chrome OS, Chromium OS

Open the app called "Terminal" or "Command Line". Type this command and press Enter. `sudo emerge --ask dev-java/-jre-bin` and enter your password when prompted. (I'm actually not sure about this; Gentoo is very different from other Linux systems.)

## Any other Linux distro
Google it. I can't put all of them in.

## **After any Linux installation**
Enter into the Terminal: `export JAVA_HOME=/usr/lib/jvm/openjdk-11-jdk` and `export PATH=$PATH:$JAVA_HOME/bin`. Verify the installation by entering `java -version`. It shoud give back something similar to `openjdk version "11.0.8" 2020-07-14` and a few other lines after.

# How to use BlackBox

Unfortunately, you can't install the game very easily. There are various methods for running the file, however, I will show you what I think is the easiest for each platform. To download BlackBox.jar, click this link. Refer to your system's instructions for where to download it.

WARNING! Do not delete BlackBox.jar or the file you create in the instructions below. Deleting either will mean that you will have to recreate them to make the game run.

Download BlackBox.jar to your Downloads folder. If you want to choose a different folder, change what you type below (if you're sure you can figure it out). Open your favorite text editor. Some defaults are: Gedit; Kwrite; nano; vi or vim; emacs. I recommend using Gedit or Kwrite for Linux beginners. Type `#!bin/bash java -jar ~/Downloads/BlackBox.jar`. Save it with a name you can remember followed by .sh (should use "BlackBox.sh") and put on your Desktop. Open the app "Terminal" or "Command Line" and type `chmod +x ~/Desktop/BlackBox.sh`. Now double-click on the file labeled "BlackBox.sh" on your Desktop and the game should run. Some Linux distros may vary slightly, but this should work.

# Running the game after the installation
After following the above instructions, double-click on the file on your Desktop labeled "BlackBox.sh" and the game should run.