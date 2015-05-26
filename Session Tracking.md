# Session Tracking

The Loupe JavaScript agents have been build in conjunction with the [Loupe Web Logging Module](https://github.com/GibraltarSoftware/Gibraltar.Agent.Web.Module)
to provide specific user session tracking capabilities allowing you to gain a better insight into how the user is using the software.


## Session Id's

Loupe utilises two different ways for tracking your users activity:

1. The [Loupe Web Logging Module](https://github.com/GibraltarSoftware/Gibraltar.Agent.Web.Module) issues a session cookie with a unique identifier, Session Id, which is 
used on every request to enable logging of all interactions that user undertakes.
2. The JavaScript agents generate a unique id, Agent Session Id, on creation and provide that id on every message, or error, that they log.

__*NOTE:*__ if you are in the EU then you are most likely to need to advise users your site uses cookies as the Loupe cookie effectively falls under the category of
tracking cookies.

The combination of these two ids allows you to:

* link all interactions a user performs in a "session" (where session is until the browser/tab is closed)
* understand what interactions were done in separate tabs/windows during the lifetime of the cookie session

For example if you are seing data showing a user with the same cookie session Id but multiple Agent Session Ids that they are using
multiple tabs within the scope of a single "session".

All log messages record the Session Id and Agent Session Id so that you can always link a message to the appropriate session even if the messages
are received after those session have ended e.g. message sent at start up from local storage.


## Tracking other calls to the server

To help ensure that all your client interactions can be logged the agent provides a method, `clientSessionHeader,` which provides you with a 
request header to attach to any ajax requests which the Loupe Logging Module and existing agents will use when they in log information.

```

        var requestHeader = loupe.clientSessionHeader();
        var loupeHeader = {};
        loupeHeader[requestHeader.headerName] = requestHeader.headerValue;

        $.ajax({
            type: "GET",
            url: '/home/data',
            headers: loupeHeader
        }).done(function (data) {
            $('#ajaxCallResult').text("succeeded");
        }).error(function(jqXHR, textStatus) {
            $('#ajaxCallResult').text("failed:" + jqXHR.status + " " + jqXHR.statusText);
        });

```

## Overriding the Session Id

If you wish to use your own Session Id you can override the Session Id used on log messages by calling `setSessionId` this then will be utilised
by the [Loupe Web Logging Module](https://github.com/GibraltarSoftware/Gibraltar.Agent.Web.Module) and existing agents rather than the Id 
that had been set in the cookie.