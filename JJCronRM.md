# JJCronRM - OUTDATED

- [Build and Run](#build-and-run)
- [Features](#features)
- [Internal Architecture](#internal-architecture)

## Build and run

### Download
**Using git:**
- The easiest way to download **JJCronRM** is by using `git` versioning tool.
- Whole project with submodules is then downloadable via git:
```
$ git clone --recursive https://github.com/Neloop/JJCronRM.git
```
- After this `JJCronRM` directory will be created in current one.

### Build

**JJCronRM** was developed from the beginning in `Netbeans` IDE, so the easiest way to build it, is to open it as a project in `Netbeans`. This way works on both main operating systems `Windows` and `Linux`.
`Netbeans` will output jar file with libraries (in `dist` folder) which can be directly run and distributed with content of `dist` folder.

#### Linux
As mentioned **JJCronRM** can be built using `Netbeans` but there is also another more "unix like" way of doing so. Needed dependency for this way is installed `ant` build tool.

Using command line is also very simple, for building whole project, just one command is needed:
```
$ ant jar
```
Which should be applied in project root directory. This command will build java source files and create `jar` package. Generated package will be present in `dist` folder with all dependencies (libraries).

### Run
Previously generated `jar` file can be then run in command line using following command:
```
$ java -jar JJCronRM.jar
```
Where relative or absolute path can be added to `JJCronRM.jar` and everything will work just fine.

## Features

**JJCronRM** offers remote management of **JJCron** instances of cron-like application. Knowing this, features can be narrowed to comply this. Most of the features are related to controling cron on running, aka dynamically change its internal state. All features can be divided into two groups: _clients management_ and _tasks management_. Clients management generally means management of all actively connected clients. Tasks management concerns only tasks on one client which is currently active.

![Layout](https://github.com/Neloop/JJCron/blob/main/jjcron-rm/src/doc-files/layout.png)

### Clients management
Overall management of active clients, contains connecting, disconnecting and some other general work.

#### Connect to remote instance
One of the key features which allows manager to actually connect to remote **JJCron** instance. This action can be done by clicking on `New connection` button in top left corner. Remote client has to be alive and active, there is no way how to launch not started client.

![New connection](https://github.com/Neloop/JJCron/blob/main/jjcron-rm/src/doc-files/new-connection.png)

After clicking on `New connection` button dialog with some client address information details should display. If given datas are correct then newly connected client should appear in _clients list area_ located at the left side of application.

#### Disconnect from client
Action accessible through `Disconnect` button located at top right corner in _client actions area_. This will disconnect manager from client but does not shut it down, however this functionality is also provided on different button. After successful disconnection client should disappear from _clients list area_.

#### Shutdown active client
On `Shutdown` button there is functionality similar to disconnection from active client. Except this time client will be shutdown and also disconnected from manager. This means that after this action instance of cron will be closed and cannot be start using manager.

#### Pause client
`Pause` client button is also located at _client actions area_ and through this action client can be stopped for a moment or two. Pausing client will cause halt of all scheduled task immediately. After clicking on `Pause` button it should change its description to `Unpause`. Behaviour of `Unpause` is reverse of pausing, all tasks which are loaded on cron will be again rescheduled and started again.

#### List Cron Tasks of client
Clicking on `List Cron Tasks` button displays list of tasks in _tasks list area_. This should be all currently scheduled tasks on active client. There is also diplayed _tasks action area_ which is used for tasks management. Tasks list of client can be also closed by clicking on `Close Cron Tasks` button which should appear after clicking on `List Cron Tasks`.

### Tasks Management
Located in _tasks list area_ of application, this area contains list of currently scheduled tasks, details about selected task and _tasks action area_ where can be found buttons for tasks management. All changes (adding or deleting task) are temporary, but can be persisted with `Save to Crontab` button.

#### Refresh tasks list
Aka. force refetch of tasks from client. By default tasks lists are cached in manager application. Hence there does not have to be up-to-date information. And thats point where `Refresh` button enters the scene.

#### Add task
New tasks can be created and scheduled on connected client. This is done through `Add task` button which will launch dialog in which all needed details should be filled. After successful creation of new task, it will be sent to client and scheduled for execution, task list will be refreshed automatically.

![Add task](https://github.com/Neloop/JJCron/blob/main/jjcron-rm/src/doc-files/add-task.png)

#### Delete task
Clicking on `Delete task` button in _tasks action area_ will immediately delete currently selected task from client execution.

#### Reload crontab
Action which is triggered after clicking on `Reload Crontab` button. On client this means that crontab which was used for loading of tasks at the start of the cron will be reloaded again and loaded tasks will be newly scheduled. Old tasks are stopped and therefore lost for good.

#### Save to crontab
During work with remote manager there can be done changes to client which should be saved. This can be done using `Save to Crontab` button. Clicking on it will trigger action which will save all currently executing tasks on client back to crontab which was loaded on cron startup. Therefore dynamic remote changes will be persistent.

## Internal Architecture

**JJCronRM** is `JavaFX` application which does not use `FXML` format for specifying layout. This is done by purely usage of `JavaFX`. To avoid one almighty class which defines whole layout with all actions, application was internally divided into "pane holders" which manage particular areas of UI and are quite separated from each other. This step allowed to have multiple UI classes with some pretty straightforward functions and permissions.

Alongside UI classes there are parts which implements some kind of logic, although whole application serves purpose of management and most of the logic is provided on remotely accessible **JJCron** instances. Therefore in application there are more like holders, wrappers or helper structures.

![Internal Architecture](https://github.com/Neloop/JJCron/blob/main/jjcron-rm/src/doc-files/architecture.svg)