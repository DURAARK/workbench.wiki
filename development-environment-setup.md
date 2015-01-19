## What are we going to do?

This page describes how to setup the development environment for DuraArk in four steps. This is what we will do:

* Installation of the prerequisites: git, Node.js, npm, Ruby, Compass, Grunt and Bower
* Connect to the revision control system *Gitlab* via an SSH key
* Initial download of the DuraArk **Workbench** source code via *Gitlab* (or more precisely, the *git* tool)
* Installation of the tools and libraries necessary to run the DuraArk **Workbench**
* Startup of the development server

The outcome of this setup is a solid and efficient development environment for web applications. It provides:

* Sophisticated source code revision control via *git*
* A web frontend for managing the development process with issue and bug tracking, wiki pages, commit overview and comment functionality
* A development webserver serving the DuraArk **Workbench** that supports live-reloading (when you change a piece of Javascript, CSS or HTML code the server automatically reloads and shows the current state of the application)
* A toolchain that supports the creation of production-ready releases of the web application with minification, uglification, size optimization of images, etc.)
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

## Second step: Connect to *Gitlab*

DuraArk's code management is done with git, which we use via the fabulous *Gitlab* web-interface, which provides additional tools like a wiki (which is where this page is created in), an issue tracker and a release management system. To get the source code onto you local computer use the following command line there is one step that is necessary only once per computer you are working on: the creation of an SSH key to connect to the *Gitlab* system. This is necessary as - for security reasons - the system does not provide a traditional username/password authentication system for authentication.

To generate your personal SSH key follow the first two steps of this explanation given in the link below. **Note**: The description is targeted for the *GitHub* system, but the first two steps are identical for both systems. When it comes to making the generated SSH key known to the system please head back to this page here and follow the given steps.

First, follow the first two steps of this page: https://help.github.com/articles/generating-ssh-keys. The last step of in Step 2 - adding the key to the ssh-agent - is optional for our setup, if it works that's fine, if an error message is given (depending on your local setup) that is fine, too. Be sure to perform the steps mentioned there within the *Git Bash*, a tool that was installed implicitly in the *git* prerequisites step and should be available via the Windows menu. *CAUTION:* It is important to not change the folder location that is suggested by the system. This is the place where *git* will search for the SSH key later on!

After generating the key copy it to your clipboard via the command line

> clip < ~/.ssh/id_rsa.pub

Now log on to *Gitlab* via the URL https://triton.cgv.tugraz.at and go to the *Profile Settings* (see [this screenshot](https://triton.cgv.tugraz.at/files/note/23/profile-settings-screenshot.png) for the location). Click on *SSH keys* and add the key from the clipboard there. The name for the key is arbitrary and has no meaning to the system, choose whatever you like.

Starting from now you will be able to checkout and change the sourcecode in the repository. The next step explains how to do the code checkout (or *clone*, in git terms).

## Third step: Clone the development environment

After the SSH key setup is done it is possible to finally check out the DuraArk source  code via the command line. Open the either the *Git Bash* or the windows command line and navigate to the local folder where you want the sourcecode to be downloaded. Then do a

> git clone git@triton.cgv.tugraz.at:duraark/workbench-app.git

This will clone the code onto your local harddrive into the folder *workbench-app*.

**Note:** I described how to clone the repository with the git command line tool. However, you can use every graphical git client that you are familiar with, *Gitlab* is agnostic to that. Be sure to setup the SSH key correctly in your preferred tool, though.

## Fourth step: Startup the Webserver

The *workbench-app* is an application that makes use of the Yeoman toolchain (http://yeoman.io, we used it in the Prerequisites to install Grunt and Bower as dependencies) to provide a developer with a default environment that provides (amongst others, I highly recommend to have a look at their website where you can find some concise introductory videos) a fully configured server environment, automatic SASS compiling, live reloading when changing code, etc.

After you did a fresh clone of the repository it is necessary to first install all the dependent libraries the *workbench-app* is build upon, as well as the tools necessary for the build environment. This is easily accomplished in executing the following command within the *workbench-app* folder:

> npm install && bower install

To finally start the webserver that delivers the *workbench-app* and to start coding fire up the server with the command line:

> grunt

within the *workbench-app* folder.

(At this point it is not important what the *grunt* command is doing, read through the Yeoman website to get a understanding of the tools involved within the Yeoman tool chain).

If everything worked you should see a few lines on the command line and your default browser will startup a page at http://localhost:9000.

Et voila, say "Hello!" to the *workbench-app*.

### Optional fifth step: Additional module installations that might be necessary ###
In case you receive the error 
```
module.js:340
    throw err;
    ^
Error: Cannot find module 'npmlog'
```
issuing the command

> npm install npmlog

might do the trick for you 