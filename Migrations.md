You can use use the [migration generator](https://github.com/interagent/pliny/blob/master/lib/pliny/commands/generator/migration.rb) to create a new Sequel migration to modify your database schema.

Create a new migration like:

```
$ pliny-generate migration "add phone to artists"
created migration ./db/migrate/1438776880_add_phone_to_artists.rb
```

It will create an empty migration:

```ruby
Sequel.migration do
  up do
  end

  down do
  end
end
```

You can edit the migration to suit your needs and then run it with:

```
$ rake db:migrate
```

Further reading:

- [Sequel Migrations](http://sequel.jeremyevans.net/rdoc/files/doc/migration_rdoc.html)
- [Sequel Schema modification methods](http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html)