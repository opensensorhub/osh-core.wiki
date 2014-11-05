This guide is meant to help you setup a development environment based on the Eclipse IDE so that you can extend SensorHub with your own sensor drivers, web services and other components.

Don't forget to send us a Pull Request if you want to contribute your work back to this project. Other users may be interested by your modules and bug fixes! Of course, contributing new modules to the community is optional as our license does not prevent proprietary and commercial derived work. However, keep in mind that **if you modify the source files we provide you have to make it available publicly in source form**. 


## Explore

If you just want to explore the code, you can browse the source online right here on Github. Alternatively you can download it to your computer using the git program (please see the next section if you want to do just that).


## Download and Build

Below are the steps to download and build the code using either command line tools or the Eclipse IDE.


#### Using Command-Line Tools

If you want to build the code and run it on your computer, you'll need the `git` and `maven` programs.
First clone the code repository locally using the following command:

     git clone http://github.com/sensiasoft/sensorhub

This will create a folder called "sensorhub" containing the code of the different Maven modules in your current directory. You can then build the project by launching the following commands:

     cd sensorhub
     mvn clean install 


#### Using Eclipse

We provide Eclipse project configuration directly from the repository so it is the easiest way to get started, especially if you're already familiar with Eclipse. 

1. Pre-requisites
  Make sure you have the following Eclipse components installed :
  * Eclipse Helios or newer (the exact steps described here are for Kepler)
  * Egit plugin for Eclipse
  * Maven plugin for Eclipse M2E (you can install it using the "Help > Install New Software..". You will find it under the "Collaboration" section of the Kepler releases repository) 

2. Clone the project in your Eclipse workspace
  * In the Package Explorer, right click and select "Import" from the popup menu
  * Open the "Git" category, select "Projects from Git" and click "Next"
  * Select "Clone URI" and click "Next"
  * In the "URI" text box, enter the URL of the sensorhub repository "https://github.com/sensiasoft/sensorhub.git"
  * 


## Contribute

If you want to contribute, please follow the following step:

### Fork the project

The first step is to fork the project by clicking the Fork button on Github. This will clone the original code to your own account so you can then modify it and/or add to it as you will.

Forking the project this way allows us to incorporate your contribution more easily to the main development branch, plus it lets us see who everybody is up to even before a pull request is submitted.

### Clone your own repository

Clone your new Github repository locally by following the steps in the *Download and Build* section using your fork URI instead of the *sensiasoft* branch URI.

### Contribute your code

So that we can incorporate your changes to the main branch, please send us a *Pull Request* via GitHub describing your improvements in as much detailed as you can. We'll do our best to process *Pull Request* as fast as possible.
Thanks in advance for your contribution!