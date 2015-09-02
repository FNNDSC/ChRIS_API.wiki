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
 +--'comment'
 |     |
 |     +-- 'contents': Some comment
 |
 +--'title'
 |     |
 |     +-- 'contents': Title of the Feed
 |
 +--'note'
 |     |
 |     +-- 'contents': Rich text or HTML notes pertaining to Feed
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
                                             |
                                             +-- 'contents': information and control data relevant to plugin
                                             |
                                             +--'data'
                                                   :
                                                   :
                            
```

As is evident in the tree view above, a Feed contains at the "top" level four elements: 'comment', 'title', 'note', and 'data'.

## title

This is the title of the Feed and can contain UI elements (delete, share, etc).

## note

The 'note' element is a rich-text (HTML) widget allowing for free form annotations to the Feed. This can be a textual description of an experiment, images, links, etc.

## comment

The 'comment' element is a slashdot-style set of comments made by various users who share the Feed.

## data

The 'data' element is the main center point of the Feed. It contains a 'visualView' (i.e. an embedded visual viewer), a 'fileView' (i.e. an embedded file system browser), and a 'plugin' element.

## plugin

The 'plugin' element defines the transition from one data view to another. It contains a library of operations to perform on the data, and once executed, the results are nested into another 'data' element off this 'plugin'.
