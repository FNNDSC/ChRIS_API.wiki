# Feed Logical Structure

## Overview
This page describes the logical structure of a ChRIS Feed element.

## Feed
A Feed is essentially a nested container:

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
              +-- 'contents': plugins applicable to data
              |
              +-- 'selected': plugin that has been selected, and all relevant control data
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
                            +-- 'contents': plugins applicable to data
                            |
                            +-- 'selected': plugin that has been selected, and all relevant control data
                            :
                            :
                            :
                            
```