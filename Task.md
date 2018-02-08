A task is a plugin located in `${MULLE_MONITOR_DIR}/libexec`. The filename is
the name of the task with '-task.sh' appended. This task file is a shell
script plugin, that is "sourced" into **mulle-monitor**.

It must contain a function called `task_<task>_main()`, that will be called
by the monitor.

e.g. The task is "hello"

File `${MULLE_MONITOR_DIR}/libexec/hello-task.sh`:

```
task_hello_main()
{
   echo "VfL Bochum 1848"
}
```

You can manage tasks using the `mulle-monitor task` command.