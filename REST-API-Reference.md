# REST API Reference

**THIS PAGE HAS OBSOLETE INFORMATION. UPDATES SOON**

## Overview

This page details the REST API reference to ChRIS.

### GET verbs

#### Load list of Feeds

````
GET /v1/Feeds
````

This returns a list of Feeds, defaulting to Feeds-by-name 

To explicitly return a list of Feeds-by-name:

```
GET /v1/Feeds/NAME_*
```

To explicitly return of list of Feeds-by-ID:

```
GET /v1/Feeds/ID_*
```


#### Load a specific Feed

To load a specific Feed, i.e. Feed 1234

````
GET /v1/Feeds/1234
```

#### Get a list of Plugins at the Feed level

````
GET /v1/Feeds/Plugins
````

#### Get a list of dataviews for a given feed

````
GET /v1/Feeds/1234/DataViews
````

#### Get the specific contents of the root DataView

````
GET /v1/Feeds/1234/DataViews/0
````

#### Get the plugins associated with a dataView

````
GET /v1/Feeds/1234/DataViews/Plugins
````

### PUT verbs

#### Create a new Feed 

````
PUT /v1/Feeds/new
````

#### Create a new DataView in a given plugin

````
PUT /v1/Feeds/1234/DataView/new
````


