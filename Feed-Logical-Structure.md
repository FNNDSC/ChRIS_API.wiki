# Feed Logical Structure

## Overview
This page describes the logical structure of a ChRIS Feed element.

## Feed
A Feed is essentially a nested container that can be described in a directory tree-like structure. This organization also facilitates REST API type addressing.

```
o
 \
 |
 +--'desc': An internal description
 |
 +--'title'
 |     |
 |     +-- 'contents': Title of the Feed
 |
 +--'note'
 |     |
 |     +-- 'contents': Rich text or HTML notes pertaining to Feed
 |
 +--'comment'
 |     |
 |     +-- 'contents': A slashdot-style comment tree
 |
 +--'data'
      |
      +--'visualView'
      |       |
      |       +-- 'contents': data pertinent to visual view
      |
      +--'fileView'
      |       |
      |       +-- 'contents': data pertinent to file browser view
      |
      +--'plugin'
              |
              +-- 'treeInfo': addressing information for selected plugins at this level
              |
              +-- 'contents': plugins applicable to data
              |
              +-- 'selected-0': plugin '0' that has been selected
                      |
                      +-- 'contents': information and control data relevant to plugin
                      |
                      +--'data'
                            |
                            +--'visualView'
                            |       |
                            |       +-- 'contents': data pertinent to visual view
                            |
                            +--'fileView'
                            |       |
                            |       +-- 'contents': data pertinent to file browser view
                            |
                            +--'plugin'
                                    |
                                    +-- 'treeInfo': addressing information for selected plugins at this level
                                    |
                                    +-- 'contents': information and control data relevant to plugin
                                    |
                                    +-- 'selected-0': plugin that has been selected
                                    |        |
                                    |        +-- 'contents': information and control data relevant to plugin
                                    |        |
                                    |        +--'data'
                                    |              :
                                    |              :
                                    |
                                    +-- 'selected-1': plugin that has been selected
                                             |
                                             +-- 'contents': information and control data relevant to plugin
                                             |
                                             +--'data'
                                                   :
                                                   :
                            
```

As is evident in the tree view above, a Feed contains at the "top" level four elements: 

* <tt>title</tt>
* <tt>note</tt>
* <tt>comment</tt>
* <tt>data<tt>

## <tt>title</tt>

This is the title of the Feed and can contain UI elements (delete, share, etc).

## <tt>note</tt>

The <tt>note</tt> element is a rich-text (HTML) widget allowing for free form annotations to the Feed. This can be a textual description of an experiment, images, links, etc.

## <tt>comment</tt>

The <tt>comment</tt> element is a slashdot-style set of comments made by various users who share the Feed.

## <tt>data</tt>

The <tt>data</tt> element is the main center point of the Feed. It contains a

* <tt>visualView</tt>: an embedded visual viewer
* <tt>fileView</tt>: an embedded file system browser
* <tt>plugin</tt>: a plugin element that itself contains a nested/variable tree

## <tt>plugin</tt>

The <tt>plugin</tt> element defines the transition from one data view to another. It contains the following elements:

* <tt>contents</tt>: a list of plugins that can operate on the contents of the 'data' container
* <tt>treeInfo</tt>: a list of branches from this level. Each plugin that is run against the 'data' container will create a new <tt>selected-<N></tt> tree.
* <tt>selected-0</tt>: a branch to the results of the first plugin that had been selected.
* <tt>selected-1</tt>: a branch to the results of the second plugin that might have been selected at this level.

## REST calls

The REST calls closely mirror the Feed tree structure.

### Getting a Feed

```
GET /v1/Feed/ID_1
```

### Getting an element from a Feed

```
GET /v1/Feed/ID_1/note
GET /v1/Feed/ID_1/title
GET /v1/Feed/ID_1/comment
GET /v1/Feed/ID_1/data
```

### Getting a 'data' container