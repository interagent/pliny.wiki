Rails is one of the most opinionated web frameworks out there, and yet it still leaves a lot of decisions up to the developer: Postgres or MySQL? Minitest or RSpec? Sequential ids or uuids?

Writing APIs for over a decade has made us pretty particular about these decisions. Some save us production headaches, some [help avoid data leaking](http://mashable.com/2015/04/28/twitter-earnings-selerity/), and some honestly just don't matter (but having a standard matters a lot once you're in a team, so we make these decisions anyways).

Pliny aims to wrap all the best practices we've cultivated around writing and maintaining APIs at Heroku.