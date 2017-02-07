# Getting started

Getting lumberjack to work is easy, following minimal setup is enough:

### Minimal setup

    FileLoggingSetup fileLoggingSetup = new FileLoggingSetup(context);
    NotificationLoggingSetup notificationLoggingSetup = new NotificationLoggingSetup(iconId)
            // optional, if you want to be able to switch through your groups in the notification
            .withFilters(LOG_GROUPS);

    L.setLogFormatter(new DefaultLogFormatter(5, true, true));

    Timber.plant(new ConsoleTree(true, true));
    Timber.plant(new FileLoggingTree(true, fileLoggingSetup ));
    Timber.plant(new NotificationLoggingTree(context, true, notificationLoggingSetup ));

### Minimal setup explanation

* _Formatter_  
The library comes with a default log formatter, which allows to define how the logs should be formatter. One formatter MUST be provided, an exception is thrown otherwise. The above formatter is set up in a way, that it will print arrays and collections in a pretty way and it will print the first 5 values of an array in new lines as well.

* _ConsoleTree_  
No setup needed! Just pass in a boolean `combineTags`which defines, if groups will be used for filtering only or if you want to print groups in addition to the calling class name as well and the boolean `withLink`which defines if every log messages should have a clickable link appended which will directly open the corresponding line in the corresponding class if you click on it.

* _FileLoggingTree_  
Initialise a `FileLoggingSetup`, which will log to the apps cache directory. It creates a new file every day and keeps 7 days of log history.

* _NotificationLoggingTree_  
Initialise a `NotificationLoggingSetup` and provide a icon id for the notification and add all groups that the notification should be able to switch through (optional).

        NotificationLoggingSetup NOTIFICATION_LOG_SETUP = new NotificationLoggingSetup(iconId)
            // optional, if you want to be able to switch through your groups in the notification
            .withFilters(LOG_GROUPS);

### To see an example, just check out the demo app:

[Demoapp](https://github.com/MFlisar/Lumberjack/blob/master/demo/app/src/main/java/com/michaelflisar/lumberjack/demo/MainActivity.java)

[Demo Lumberjack Setup](https://github.com/MFlisar/Lumberjack/blob/master/demo/app/src/main/java/com/michaelflisar/lumberjack/demo/L.java)