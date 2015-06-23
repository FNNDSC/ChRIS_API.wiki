# REST API Reference

## Overview

This page details the REST API reference to ChRIS.

### GET verbs

#### Load list of Feeds

````
GET /Feeds
````

This returns a list of Feed IDs

#### Load a specific Feed

To load a specific Feed, i.e. Feed 1234

````
GET /Feeds/1234
```

#### Get a list of Plugins at the Feed level

````
GET /Feeds/Plugins
````

#### Get a list of dataviews for a given feed

````
GET /Feeds/1234/DataViews
````

#### Get the specific contents of the root DataView

````
GET /Feeds/1234/DataViews/0
````

#### Get the plugins associated with a dataView

````
GET /Feeds/1234/DataViews/Plugins
````

### PUT verbs

#### Create a new Feed 

````
PUT /Feeds/new
````

#### Create a new DataView in a given plugin

````
PUT /Feeds/1234/DataView/new
````


