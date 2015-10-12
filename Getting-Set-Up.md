# Setting up your environment

## Purpose

This page documents how to setup your local environment to interact with the ChRIS API Simulated Machine.

## Pre-requisites: UNIX baseline, node, and bower

**NB! The test/dev environment is un*x based - specifically Ubuntu (15.04+) and/or Mac OS (10.10+). Behaviour on Windows is undefined and not expected to work. If you are on Windows, it is strongly recommended to create an Ubuntu VM. Getting and setting up an Ubuntu VM is beyond the scope of this document.**

Some of the modules in this package require external dependencies (mostly for filling up dummy loremipsum type text in comments / notes / title). These dependencies are installed/handled by <tt>bower</tt> (part of node.js).

### Ubuntu

On Ubuntu, you will need to install: <tt>nodejs</tt>, <nodejs-legacy</tt> and <tt>npm</tt>.

```
sudo apt-get install nodejs-legacy nodejs npm
```

### General Linux and Mac

Assuming you have a working nodejs on your system, install bower with: 

```
sudo npm -g install bower
```

## Check out repository

With the pre-requisites satisfied, you can now check out the repository:

```
git clone https://github.com/FNNDSC/ChRIS_API.git
```

## Update/install required dependencies

With the main repository checked out, install the required dependencies:

```
bower update
```

