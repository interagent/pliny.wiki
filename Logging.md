Pliny logs basic information from your app automatically, and offers helpers so you get the most out of logging in your app.

You can see what is logged by Pliny by booting your app and making a request to it. The output in your server process should look similar to this:

```
13:37:43 web.1    | request_id=394dde00-6d0b-48f4-a272-69d403a12d4b instrumentation at=start method=GET path=/
13:37:43 web.1    | request_id=394dde00-6d0b-48f4-a272-69d403a12d4b instrumentation at=finish method=GET path=/ route_signature=/ status=200 elapsed=0.013
```

The first thing to note here is that Pliny apps are configured to log to `stdout`. That's because we consider [logs as streams, and not files](http://adam.herokuapp.com/past/2011/4/1/logs_are_streams_not_files/).


Further reading:

- [Log as Data presentation](https://www.youtube.com/watch?v=rpmc-wHFUBs)
- [Logs Are Streams, Not Files](http://adam.herokuapp.com/past/2011/4/1/logs_are_streams_not_files/)