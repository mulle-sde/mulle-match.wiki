### Event pipeline

The basic pipeline is:

`event -> action-filter -> filename-filter -> callback-filter -> task` 

Incoming event commands like READ or CLOSE are quickly matched for interesting actions.
Then the filename of the event is hopefully also rather quickly matched by the filename-filter.
I would assume that all this is fast enough, so that incoming events don't clog the monitor.

## Problems

#### Slow callbacks

A problem could be the callback. The callback is supposed to determine a task and return quickly. It is run **synchronously**. The task is then run in **asynchronously**, and the dispatch of it should be fast enough.

Bur there is no guarantee that the callback is fast, due to it being external, and maybe sometimes it may
make sense to write a slow callback. In a scenario like this you can use the `--pause` option to stop the monitor during callback/task processing and resume afterwards. The downside of this is, that events can be lost. Tasks would still be running **asynchronously** though in this scenario.

You can also force the task to run **synchronously** with the `--synchronous` option.

#### Too many events during building

If you aren't ignoring the **build** folder in your `ignore.d`, you will get a ton of events during builds, which will slow everything down. It could lead to vicious circles, when headers are copied into the build folder, as this may preempt the build and retrigger a new one.

#### Events for files created in the top directory are missed

Since the monitor only monitors non-ignored folders, files that appear after the start of the monitor will be missed. With the `-a` option you can let the monitor monitor all files and folders, but you may run into the "too many events" then.

> A solution would be to tell fswatch to monitor top non-recursively and the rest recursively.

 

 