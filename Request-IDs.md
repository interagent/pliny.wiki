Request IDs are a unique identifier associated with every single request your Pliny API receives.

You don't need to do anything to setup or enable Request IDs in your app;  they are simply appended to everything logged within that request thanks to [[log contexts|Logging]], and are available in the Rack environment in case you need the identifier in your app logic (eg: to audit):

```ruby
post '/users' do
  user = Mediator::Users::Creator.run(
    email: params[:email],
    request_id: env['REQUEST_ID'])
  encode(user)
end
```

They are also rendered to users via the `Request-Id` response header so you can quickly trace responses down:

```
$ curl -v http://localhost:5000 | grep Request-Id
< Request-Id: 095dbcd5-a4de-4d2e-a609-fdbe72ca7c01
```

Pliny also takes request ids supplied by clients, which is crucial to trace workflows in a distributed environment:

```
$ curl -v -H "Request-Id: d1359391-ecf0-4510-b96d-18edb88c1a31" \
  http://localhost:5000 | grep Request-Id
< Request-Id: d1359391-ecf0-4510-b96d-18edb88c1a31
```

Supply request ids to all API requests that you make to facilitate debugging.

Further reading:

- [Tracing Request IDs](https://brandur.org/request-ids)