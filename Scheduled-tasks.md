There are several alternatives out there for you to run a scheduled task in your app. It can be as low level as [setting up a crontab in EC2](http://www.coppelia.io/2012/01/ec2-tutorials-scheduling-tasks-on-ec2-using-crontab/), or as high level as installing the [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler) add-on to your app.

But sometimes you need more. Maybe you're not able to change your tasks the way you want, maybe you need more control and introspection around task execution, maybe you want to test the whole thing... When this time arrives, we suggest bringing the scheduling to your app with [Clockwork](https://github.com/tomykaira/clockwork).

Further reading:

- [Rethinking Cron](http://adam.herokuapp.com/past/2010/4/13/rethinking_cron/)