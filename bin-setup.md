Several companies and projects adopt the `bin/setup` standard to help developers onboard and ready to work faster. The idea is to do wrap everything someone needs to start developing your app in a single script.

In Pliny this means:

- Installing dependencies with Bundler
- Generating the `.env` file from a sample
- Creating databases for development & tests

Look at [`bin/setup`](https://github.com/interagent/pliny/blob/master/lib/template/bin/setup) in your Pliny app for more info!

Further reading:

- [bin/setup on Thoughtbot](https://robots.thoughtbot.com/bin-setup)
- [bin/setup lands in Rails](https://github.com/rails/rails/pull/15189)
- [Unsucking Your Team's Development Environment](http://zachholman.com/talk/unsucking-your-teams-development-environment/)