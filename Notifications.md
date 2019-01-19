When there is something to tell the user, the plugin will try to utilize [Chrome notifications](https://developer.chrome.com/apps/notifications). These notifications can be disabled and if so plugin will not try to show not important notifications like

![](https://github.com/Skamaniak/TodoistChromeExtension/blob/master/documentation/NotImportantNotification.png "Not important notification")

If there is something critical (errors, problems with Todoist API) that needs to be told to the user and notifications are disabled, the plugin will use popup window instead.