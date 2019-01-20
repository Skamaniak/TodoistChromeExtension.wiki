The page describes advanced configuration options. You can access it by right-clicking the plugin icon in the browser and select Options. Then at the bottom of the options page click the `Show advanced options...` link.

> Please do not change anything in advanced configuration unless you are absolutely sure what you are doing

Now you should see new fields named `URL Regex` in each one of Gmail, Confluence, Jira and Generic Website sections.
These are used internally by the plugin for identifying the website and allows customised script injection. The plugin uses different scripts for scraping data from each supported websites so features like Jira issue priority reflection or getting data about the email sender are possible. If you change the regex, you may break the website recognition mechanism and thus break the plugin.

#### Why is it configurable then?
Plugin now supports only cloud versions of Jira and Confluence but maybe you have your own under a different URL, regex customization allows you to use the plugin even with your own Jira or Confluence instance.
Another reason could be that you do not want the plugin to inject anything on some pages (although it should be always safe) so you can update the URL regex for `Generic Websites` to exclude some.

#### How the site recognition work?
Every time the user opens a website, the plugin tries to inject correct content scripts as described above. You may have noticed that some regexes are overlapping (e.g. the one for generic websites `.*` covers any website), because of that, the regexes are applied in a certain order
1. Gmail
2. Confluence
3. Jira
4. Generic Website

First matching will cause the respective scripts to be injected. That means if you, for example, change Gmail regex to be `.*`, then it will always match, other regexes will not be even evaluated and the plugin will think that every page is Gmail.
The order is fixed and cannot be changed.