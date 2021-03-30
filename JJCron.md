# JJCron - OUTDATED

- [Build and Run](#build-and-run)
- [Using as library](#using-as-library)
- [Crontab Description](#crontab-description)
- [Internal Architecture](#internal-architecture)

## Build and Run

### Download
**Using git:**
- The easiest way to download **JJCron** is by using `git` versioning tool.
- Whole project with submodules is then downloadable via git:
```
$ git clone --recursive https://github.com/JJCron/JJCron.git
```
- After this **JJCron** directory will be created in current one.

### Build

**JJCron** was developed from the beginning in **Netbeans IDE**, so the easiest way to build it, is to open it as a project in here. This way works on both main operating systems **Windows** and **Linux**.
**Netbeans** will output jar file with libraries (in `dist` folder) which can be directly run and distributed with content of `dist` folder.

#### Linux
As mentioned **JJCron** can be built using **Netbeans** but there is also another more "unix like" way of doing so without need of installing mentioned IDE. Needed dependency for this way is installed `ant` build tool.

Using command line is also very simple, for building whole project, just one command is needed:
```
$ ant jar
```
Which should be applied in project root directory. This command will build java source files and create jar package. Generated package will be present in `dist` folder with all dependencies (libraries).

### Run
Previously generated jar file can be then run in command line using following command:
```
$ java -jar JJCron.jar
```
Where relative or absolute path can be added to `JJCron.jar` and everything will work just fine.

#### Command line parameters
- **-h, --help**: Shows help message which will contain proper description for running `JJCron`.
- **-c, --config FILE**: Specifies file in crontab format which will be loaded and parsed into scheduled tasks. Can be in `Unicode` encoding and use any newlines possible.
- **-p, --rm-port PORT**: Specifies port of remote management, which will be launched only if rm-name option was given
- **-n, --rm-name NAME**: Remote management name of registered object in RMI registry. If this option is stated, then `JJCron` instance will launch management interface which can be remotely accessible through RMI technology.

## Using JJCron as a library

`JJCron` as stated can be used as library but there is no special support for that. Basically project will only build _jar_ file with executable application but not with ready to use library. However built _jar_ file will of course contain all class files and thus can be used as library as well if provided on classpath or included in some chosen **IDE**.

### Example of usage
```
// construct task scheduler without TaskFactory
TaskScheduler ts = new TaskScheduler(null);
// schedule task for its first execution point
ts.addTask(new PrintDotTask());
// wait till execution will be stopped by calling exit() function
ts.justWait();

// make task scheduler with implementation of TaskFactory
ts = new TaskScheduler(new TaskFactoryImpl());
ts.addTask(new PrintDotTask());
// create task from given metadata and schedule it
ts.addTask(new TaskMetadata(
        new CrontabTime("*", "*", "*", "*", "*", "*"), "echo hello"));
```

## Crontab Description

`Crontab` is general configuration file and format which can be parsed by `cron` scheduling applications. Users can define their periodical jobs in `crontab` and these jobs will be executed by `cron` which will load specified `crontab`.

Format of configuration is following:

```
 #  ┌──────────── sec (0 - 59)
 #  │ ┌───────────── min (0 - 59) 
 #  │ │ ┌────────────── hour (0 - 23)
 #  │ │ │ ┌─────────────── day of month (1 - 31)
 #  │ │ │ │ ┌──────────────── month (1 - 12)
 #  │ │ │ │ │ ┌───────────────── day of week (1 - 7) (1 = Monday, 7 = Sunday)
 #  │ │ │ │ │ │
 #  │ │ │ │ │ │
 #  * * * * * *  command to execute
```

### Time Units
General format of time unit is defined and can be used in all time unit columns. Time units are all mandatory and should be supplied, year is not supported. `JJCron` does not support some special `crontab` features like ranges, question marks, hashes or last day and weekday.

In general units format there are four main ways of define values:
```
0      * * * * * cmd  # single value
0,2,10 * * * * * cmd  # list of values
*      * * * * * cmd  # asterisk
*/2    * * * * * cmd  # first type of period
/2     * * * * * cmd  # second type of period
```
- **Single value**
  - Only one value from specified range which can vary in different time units.
  - Task is scheduled on this time value exactly.
- **List of values**
  - Array of single values separated with comma `,`.
  - List cannot contain whitespaces and has to be compact without any spaces.
  - Task can be scheduled on one of time points from list.
- **Asterisk**
  - Simple asterisk which means scheduling on all time values from time unit whole range.
- **Period**
  - Can be defined either with prefix `*/` or with only `/`, after this single value should follow.
  - Task will be scheduled in interval given by provided single value.
  - Value given after appropriate prefix has to be in time unit range and also be divisible by period of specified time unit.
  - *Example:*
    - For seconds only these values are supported: `/1`, `/2`, `/3`, `/4`, `/5`, `/6`, `/10`, `/12`, `/15`, `/20`, `/30`.
    - Value `/0` cannot be used due to zero division, value `/60` is not permitted due to not fitting into second values range.

| Time Unit | Integral Values | Special Values |
| --- | --- | --- |
| Second | 0-59 | _ |
| Minute  | 0-59 | _ |
| Hour  | 0-23 | _ |
| Day of Month | 1-31 | _ |
| Month | 1-12 | JAN-DEC |
| Day of Week | 1-7 | MON-SUN |

- **Month:**
  - In month abbreviations of month names can be used.
  - Abbreviations are three character words and can be used as single value or as element in list.
  - Month abbreviation is always made of three first characters from month name.
  - Possible values are: `JAN`, `FEB`, `MAR`, `APR`, `MAY`, `JUN`, `JUL`, `AUG`, `SEP`, `OCT`, `NOV`, `DEC`.
- **Day of Week**
  - Day of week can be defined using days abbreviations.
  - All of them are three character words that can be used as single value or as value in list.
  - Three character descriptions of days are made of first three characters from day of week name.
  - Possible values are: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN`.

### Command
Commands can have in `JJCron` two types of semantics. One is simple program which is same as in classical `cron`, second one is a bit special for `Java`. `JJCron` can after declaring so load `Java` classes and schedule them like normal tasks.
- **Programs:**
  - This option is taken from classical `cron` and have similar functionality with one big catch.
  - Command which is in `crontab` will be executed as external program.
  - The catch is inherited from `Java` way of executing external commands.
  - `Java` exec() function will not process properly command with multiple subcommands or chain of commands.
    - example: `echo "hello" > hello.txt`
  - Above example will be executed as run binary `echo` with `"hello" > hello.txt` parameter.
  - This sadly means that usually external script with chain of commands has to be supplied.
- **Java classes:**
  - `JJCron` can in special conditions load `Java` classes and treat them as normal `cron` tasks.
  - This can be done using `Reflection` and dynamical loading of `Java` classes.
  - Specified classes has to extends `Task` class in order to be properly loaded.
  - Besides `Task` interface class has to have either parameterless constructor or constructor which takes `TaskMetadata` as one and only parameter.
  - Command using `Java` classes has to be specially declared with `class` `XML` tag.
  - There is of course one big restriction, loaded class has to be declared on classpath.
```
* * * * * * <class>HelloTask</class>  # HelloTask class will be tried to load using Reflection on runtime
```

### Comments
In `crontab` comments can be presented but only one liners are allowed. Comment starts with character "#" and ends with the end of the line. Comment can be also on special line without task definition.
```
* * * * * * cmd  # comment is started with character "#" and last to end of the line
# but this is also possible comment
```

### Examples
```
* * * * * *     echo every second
0 * * * * *     echo every minute at first second
0 0 0 * * *     echo every day at midnight
0 0 0 1 * *     echo every first day of month
0 0 */2 * * *   echo every two hours
0 0 0 * * 2     echo every tuesday at midnight
```

## Internal Architecture

`JJCron` was from the beginning designed as modular and easy to use and extend. That means overall design and architecture is very important and should be clear and simple to learn.

`JJCron` is quite lightweight there are no complicated algorithms or class structures. Whole application has only one external dependency which is `Commons CLI` used for loading and parsing command line arguments.

The heart of `JJCron` is `TaskScheduler` class which handles everything about tasks. It creates tasks, stores them and schedule them to specified timepoints. This class is used in `Core` which handles command line arguments and parsing tasks from `crontab`, this implies that `Core` is executable class with static main method and serves as entry point to application. Modularity of above stated is evident and it is easy to figure out that `TaskScheduler` class can be used as library in another programs.

If `JJCron` is launched as remotely accessible instance (see [[command line parameters|Build and Run#command-line-parameters]] how to do that), then `ClientImpl` class is constructed in `Core`. This class handles creation of `RMI` registry and also serves as remotely accessible interface. There also has to be access to `TaskScheduler` from inside of `ClientImpl` in order to properly manage scheduled tasks.

Modularity of `JJCron` is also observable in other parts of project. All units, tasks, factory methods and even parsers are extendable/implementable and can be redefined thus other implementations can be used very easily.

![Internal Architecture](https://rawgit.com/JJCron/JJCron/master/src/doc-files/architecture.svg)