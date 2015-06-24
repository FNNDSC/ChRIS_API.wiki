# RPC Typical Call Workflow

## Abstract

This page describes the typical sequence of API calls (and responses) that are used in a typical ChRIS workflow.

## Introduction

A typical workflow in the ChRIS system:

* login
* create a feed containing image data members
* prune some of the data members
* analyze the data members
* interact with the resultant analysis

## API calls and returns

### login

login

### create a feed containing image data members

First, get the list of Feeds:
````
chris.homePage.feeds_organize(schema='default')
````
Get list of plugins, set one, and run it:

````
chris.homePage.plugin.getList()
chris.homePage.plugin.set('file_browser')
chris.homePage.plugin.run()
````

