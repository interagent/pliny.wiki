After going through the [[Setup]], you can create new Pliny apps like:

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
