At the most basic level you can serialize objects to JSON directly from the endpoint with the `encode` helper:

```ruby
post do
  todo = Todo.create(params)
  status 201
  encode(
    id:    todo.id,
    title: todo.title,
    done:  todo.done)
end
```

If you find yourself needing to serialize the same object again, or sharing helpers to serialize the same attributes, Serializers are the way to go. Create a new one:

```bash
$ pliny-generate serializer todo
```

Then move the logic there:

```ruby
module Serializers
  class TodoSerializer < Serializers::Base
    structure(:default) do |todo|
      {
        id:    todo.id,
        title: todo.title,
        done:  todo.done
      }
    end
  end
end
```

You can then update your endpoint to use it:

```ruby
post do
  todo = Todo.create(params)
  status 201
  encode(serializer.serialize(todo))
end

def serializer
  Serializers::TodoSerializer.new
end
```

Notice the serializer can be reused across actions.