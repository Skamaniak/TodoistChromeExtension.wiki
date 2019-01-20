Before you start using the plugin, you need to fill in the Todoist API key. You can get the key this way
1) Log into https://todoist.com
2) Click the cog icon in the upper right corner and select Settings
3) Navigate to Integrations section and scroll down to API token 
4) Right-click at the plugin icon in the browser and select Options
5) Fill in the Todoist API token and save the dialogue

Voila! Everything should be ready now.

### Customizations
Options dialog contains more configuration

![](https://github.com/Skamaniak/TodoistChromeExtension/blob/master/documentation/PluginOptions.png "Plugin options")

#### Custom Templates
Using the dialogue you can configure templates used for the creation of Todoist tasks. In default, the plugin creates tasks as shown in the following picture

![](https://github.com/Skamaniak/TodoistChromeExtension/blob/master/documentation/TodoistInbox.png "Todoist inbox")

As you can see, inbox contains 4 tasks - one created from email, Jira issue, confluence page and generic website.
Each task is clickable and navigates directly to the resource from which it was created (e.g. directly to email detail)

You can customise templates as you will, each one of them has multiple parameters. To see all available parameters hover over the question mark icon in the Options dialogue. You can, for example, include issue type from Jira ticket or sender details from an email and much more.

#### Jira Issue Priority Reflection
There is also an option to enable reflecting of Jira ticket priority into a Todoist task.
By setting "Reflect Priority" to Yes in the Options dialogue additional configuration appears. Because there are 5 issue priorities in Jira but Todoist has only 4, you need to specify the mapping between those.

![](https://github.com/Skamaniak/TodoistChromeExtension/blob/master/documentation/JiraReflectPriority.png "Reflect Priority")

#### Advanced Configuration
You can find advanced configuration described in a [separate page](https://github.com/Skamaniak/TodoistChromeExtension/wiki/Advanced-Plugin-Configuration).