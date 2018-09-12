# Welcome to the ScheduledWorker wiki!

## Use case
The intended use case for this library is when you need a piece of code to run on a scheduled basis but you're finding that writing solid, reliable scheduler code is surprisingly tricky - you just want to write your main logic and get on with it! Enter ScheduledWorker - write an implementation of `IWorkerTask` set/load the schedule, and start it.

The point is to get up and running and writing your business logic as quickly as possible without dealing with actual scheduling logic beyond setting the frequency a task runs at.

## Not-to-use case
What this is *not* intended for (at least for the foreseeable future), is to cover more complex schedule logic such as multi-threaded tasks, particular rule-based scheduling (Easter, end-of-month, etc.) or very fine grained/very fast scheduling, e.g. many times a second.

We strongly recommend the well established [Quartz](http://www.quartz-scheduler.org/) library for those needs.

## Caveats
This library is still being build and is *not* currently production ready! Indeed, while functional to a point, there are some pending refactors that will break backward compatibility future versions. There are areas that need abstracting out (the config loading logic), and portions could use a redesign to be truely following SOLID principles.

You've been warned.
