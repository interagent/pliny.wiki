Before using Pliny you'll need to be familiar (and have available):

- Postgres with the uuid-ossp module
- Foreman, to declare processes with [Procfile](https://devcenter.heroku.com/articles/procfile)
- Ruby, Rubygems, Sinatra

Pliny is distributed as a gem. Install it like:

```bash
$ gem install pliny
```

Next: [[Getting started]]
```bash
$ pliny-new myapi
```

Next up run the [[bin/setup]] script to install dependencies, create databases, etc:

```bash
$ cd myapi
$ bin/setup
```

You can confirm your environment is setup by running tests:

```bash
$ rake
No examples found.
Finished in 0.00008 seconds
0 examples, 0 failures
```
