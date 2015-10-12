# RPC

As an alternate to the <tt>REST</tt> interface, a Remote Procedure Call (RPC) type paradigm is also available. In this paradigm you effectively call the internal python API directly over the <tt>http</tt> scheme.

## Start the Web Service in RPC mode

The web service can be started in RPC mode as follows:

```
./ChRIS_WS.py --host 10.17.24.111 --port 5555 --API RPC 
```

As opposed to REST, the RPC approach is stateful, and each call is recorded (and played back again) in the a state file specified in *each* API call. This session file *must* be consistent across all API calls for this session. The RPC paradigm more complex, but arguably more expressive way to interact with the service since one can call the internal python API directly.

## Login

For completeness sake, the login using RPC:

````
http://10.17.24.111:5555?returnstore=d&object=chris&method=login&parameters=user='chris',passwd='chris1234'&clearSessionFile=1&sessionFile=session.py
````
which returns

```json
{
    "cmd": {
        "pycode": "d=chris.login(user='chris',passwd='chris1234')"
    },
    "API": {
        "APIcall": "/?returnstore=d&object=chris&method=login&parameters=user=%27chris%27,passwd=%27chris1234%27&clearSessionFile=1&sessionFile=session.py"
    },
    "return": {
        "exec": {
            "status": true,
            "payload": {
                "message": "login credentials parsed",
                "loginDetail": {
                    "loginTimeStamp": "2015-09-10_16:28:08.586338",
                    "loginMessage": "Successful login for user chris at 2015-09-10 16:28:08.586375.",
                    "logoutMessage": "",
                    "sessionToken": "ABCDEF",
                    "APIcanCall": false,
                    "loginStatus": true,
                    "sessionSeed": "1",
                    "sessionStatus": true
                }
            }
        }
    },
    "auth": {
        "status": true,
        "authInfo": {
            "sessionSeed": "1",
            "user": "chris",
            "sessionStatus": true
        },
        "message": "Authorization info for user 'chris'."
    }
}
```

This is identical to the REST call, with the added return field <tt>cmd/pycode</tt> for the actual internal python API call made.

### Behind the scenes

The <tt>sessionFile</tt> acts as a persistent store between calls of the ChRIS Simulated Machine. The above API call is in fact parsed and assembled into a python class/method construct directly:

```
# 2015-06-01 16:13:04.502564 ?returnstore=d&object=chris&method=login&parameters=user=%27chris%27,passwd=%27chris1234%27&sessionFile=session.py
d=auth(lambda: chris.login(user='chris',passwd='chris1234'))
```

where we can clearly see how the URL args map to a function call in ChRIS.

A typical workflow in the ChRIS system:

* login
* create a feed containing image data members
* prune some of the data members
* analyze the data members
* interact with the resultant analysis

## API calls and returns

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

