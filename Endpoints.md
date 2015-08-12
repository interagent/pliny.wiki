Endpoints are used to handle requests; they specify what http verbs and paths are exposed by your API.

To create a new one:

```
$ pliny-generate endpoint todos
```

Each endpoint is implemented as a standard Sinatra app:

```ruby
module Endpoints
  class Todos < Base
    namespace "/todos" do
      get do
        serialize Todo.all
      end

      post do
        status 201
        serialize Todo.create(params)
      end
    end
  end
end
```

Further reading:

- [Intro to Sinatra](http://www.sinatrarb.com/intro.html): how to define routes, helpers, filters and more
- [Sinatra Namespace](http://www.sinatrarb.com/contrib/namespace.html)