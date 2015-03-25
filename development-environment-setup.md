## What are we going to do?

This page describes how to setup the development environment for DURAARK in four steps. This is what we will do:

* Installation of the prerequisites: git, Node.js, npm, Ruby, Compass, Grunt and Bower
* Initial download of the DURAARK **WorkbenchUI** source code
* Installation of the tools and libraries necessary to run the DURAARK **WorkbenchUI**
* Startup of the development server

The outcome of this setup is a solid and efficient development environment for web applications. It provides:

* Sophisticated source code revision control via *git*
* A web frontend for managing the development process with issue and bug tracking, wiki pages, commit overview and comment functionality
* A development webserver serving the DURAARK **WorkbenchUI** that supports live-reloading (when you change a piece of Javascript, CSS or HTML code the server automatically reloads and shows the current state of the application)
* A toolchain that supports the creation of production-ready releases of the web application with minification, uglification, size optimization of images, etc.
* A fully setup testing environment

That in mind: let's start!

## First things first: Prerequisites

Before we can start it is necessary to install some essential tools which are used by the development environment.

### git

Get the installation from **http://msysgit.github.io**. In the *Select Components* step select

* Additional icons and
* Windows Explorer integration,

in *Adjusting your PATH environment* select the second option named: Use Git from the Windows Command Prompt

The rest of the settings is fine.

### Node.js and NPM (Node Package Manager)

Node.js is used for the development environment itself (more on that topic later) and the server backend of the application. Grab the installation from **http://nodejs.org/download/**. Make sure to install the *Windows Installer* .msi. The default settings for the installation are fine.

### Ruby

Ruby is necessary as a dependency for the following *Compass* tool. The installation is available from **http://rubyinstaller.org/**. Ruby 2.0 is the suggested version.

During setup at the *Installation Destination and Optional Tasks* step select *Add Ruby executables to your PATH*.

### Compass

We'll need compass to during development for compiling SASS code (http://sass-lang.com) into ordinary CSS. Don't worry if that does not tell you anything, it will happen completely automatic later on, but Compass needs to be installed. Install it via those two command line commands:

> gem install compass

### Grunt and Bower

Those two tools are supporting the development environment. *Grunt* is a taskrunner, similar to CMake, Ant, Maven, etc. and *Bower* is a package manager for javascript libraries in the browser. The easiest way to install both of them is to execute the single command line

> npm install -g yo

Yo (http://yeoman.io) is a scaffolding tool for web applications. Every web-developer should take a quick look at the tool, it makes recurring development tasks in the field a lot more fun. That said, after executing the above line we have *Grunt* and *Bower* installed.

## Third step: Clone the development environment

The source code is hosted on Github. Open the either the *Git Bash* or the windows command line and navigate to the local folder where you want the sourcecode to be downloaded. Then do a

> git clone https://github.com/DURAARK/workbench-ui.git

This will clone the code onto your local harddrive into the folder *workbench-ui*.

**Note:** I described how to clone the repository with the git command line tool. However, you can use every graphical git client that you are familiar with, *Github* is agnostic to that.

## Fourth step: Startup the Webserver

The *workbench-ui* is an application that makes use of the ember-cli toolchain (http://www.ember-cli.com, we used it in the Prerequisites to install Grunt and Bower as dependencies) to provide a developer with a default environment that provides (amongst others, I highly recommend to have a look at their website where you can find some concise introductory videos) a fully configured server environment, automatic SASS compiling, live reloading when changing code, etc.

After you did a fresh clone of the repository it is necessary to first install all the dependent libraries the *workbench-ui* is build upon, as well as the tools necessary for the build environment. This is easily accomplished in executing the following command within the *workbench-app* folder:

> ember install

To finally start the webserver that delivers the *workbench-ui* and to start coding fire up the server with the command line:

> ember serve

within the *workbench-ui* folder.

If everything worked you should see a few lines on the command line and your default browser will startup a page at http://localhost:4200.

Et voila, say "Hello!" to the *workbench-ui*.