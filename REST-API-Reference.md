# REST API Reference

## Overview

This page details the REST API reference to ChRIS.

### Load list of Feeds

````
GET /Feeds
````

This returns a list of Feed IDs

### Load a specific Feed

To load a specific Feed, i.e. Feed 1234

````
GET /Feeds/1234
```

### Get a list of plugins at the Feed level

````
GET /Feeds/Plugins
````

### Get a list of dataviews for a given feed

````
GET /Feeds/1234/DataViews
````

#### Get the specific contents of the root dataView

````
GET /Feeds/1234/DataViews/0
````

#### Get the plugins associated with a dataView

````
GET /Feeds/1234/DataViews/Plugins
````




