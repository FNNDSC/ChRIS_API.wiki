# RPC API reference

## Overview

This page documents the main ChRIS web-based RPC API. It is organized according to main logical components, including the base objects, the homepage objects, plugin objects, feed objects, etc.

## Structure of JSON objects returned by ChRIS 

JSON objects returned by calls to ChRIS consist of four components, the actual command executed <tt>cmd</tt>, the API call string from the agent <tt>API</tt>, an authorization component <tt>auth</tt>, and finally an <tt>exec</tt> component that contains the actual output of the call.

### <tt>cmd</tt>

The <tt>cmd</tt> is the python level code that ChRIS called internally, at the scope of the main function.

### <tt>API</tt>

The <tt>API</tt> is the API string as passed from the external agent, typically a browser. ChRIS echoes this back to the client to allow for consistency checking.

### <tt>auth</tt>

The <tt>auth</tt> section contains importantly the <tt>sessionSeed</tt> for the next API call of this user. The client needs to add the correct session hash to its next call, based on the <tt>sessionSeed</tt> in order to be authenticated.

### <tt>exec</tt>

The <tt>exec</tt> section contains the JSON formatted actual output from executing the call.

## <tt>chris</tt> Base object

There is one base object in the system, the <tt>chris</tt> object itself. It is responsible for user login, session management, user configuration, etc.

### methods

| method          | parameters |
|-----------------|------------|
<tt>login</tt>    | <tt>user='<userName>',passwd='<passwd>' |   

Typical return
````json
    "cmd": { "pycode": "d=auth(lambda: chris.login(user='chris',passwd='chris1234'))" },
    "API": {
      "APIcall": "http://chris_service?returnstore=d&object=chris&method=login&parameters=user='chris',passwd='chris1234'&clearSessionFile=1"
    },
    "auth": { "sessionSeed": "1", "sessionStatus": true },
    "exec": {
      "sessionSeed": "1",
      "APIcanCall": false,
      "loginStatus": true,
      "loginTimeStamp": "2015-06-18_16:34:08.686656",
      "loginMessage": "Successful login at 2015-06-18 16:34:08.686695.",
      "logoutMessage": "",
      "sessionStatus": true,
      "sessionToken": "ABCDEF"
    }
````


## <tt>homePage</tt> object

## <tt>plugin</tt> object