In order to be a contributing member of the Krunch software sub team, you're going to need to read, write, and modify some code. The following tutorial will aid you in setting up the Development Environment we will be using.

# Eclipse Installation
The 2017 suite of text-based languages, Java and C++, utilize the current version of Eclipse as a development environment. The FRC specific tools for the chosen language are installed as Eclipse plugins.

## Locating Installers
In order to setup the development environment you are going to need to download and run the following installers:
  
* Eclipse - https://eclipse.org/downloads/ - *Choose either mars or neon*

* Java Runtime Enviroment - https://java.com/en/download/

* Java Development Kit - http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## Starting Eclipse for the First Time
The first time Eclipse starts it will ask you for the location of your workspace. A workspace is the location on disk where projects and files are stored by default. You can have more than one workspace, but it's suggested to take the default location until you have more experience with Eclipse.

![Error](http://i.imgur.com/7GaOHBJ.png)

Verify that Eclipse is compiling and running files correctly by creating a simple `Hello World` program.

![Error](http://i.imgur.com/TUHrnHd.png)

## Installing the Development Plugins
FIRST provides WPILib libraries for the development environment to aid teams in writing code specific to FRC robots. You will need to install these libraries before getting started with the robot code.

When Eclipse starts:

1. Select **Help**
2. Click **Install New Software...**
3. From here you need to add a software update site, the location where the plugins will be downloaded. Push the **Add...** button then fill in the **Add Repository** dialog with:
  1. Name: FRC Plugins
  2. Location: http://first.wpi.edu/FRC/roborio/release/eclipse/
4. Click **OK**

![Error](http://i.imgur.com/QL3Zu61.png)

![Error](http://i.imgur.com/DstuyH6.png)

### Selecting the Correct Plugin
After selecting the software update site, you will need to do the following:

1. Click the arrows if necessary to expand the WPILib Robot Development menu.
2. Select the WPILib Robot Development plugin for your desired language (you can install both if you wish to try programming in both languages)
3. Click **Next**, **Next** on the next page, then select the radio button to accept the license agreement and click **Finish**
4. If you receive a Security Warning prompt, click **OK** to continue.
5. When prompted, restart Eclipse. After Eclipse restarts and you select your Workspace (if prompted) you will see a dialog that says Installing Java. This details the installation progress of the plugins, wait for the install to complete before proceeding. This dialog should only appear when the plugins are first installed or updated.

# Library Documentation
Just as writing good code and great tests are important, excellent documentation helps others use and extend your project. FIRST provides plenty of documentation to get you started, provide best practices, and aid in solving problems. And it never hurts to have an API reference handy.
* [FRC Java Programming Resources](http://wpilib.screenstepslive.com/s/4485/m/13809)
* [WPILib Java API](http://first.wpi.edu/FRC/roborio/release/docs/java/)