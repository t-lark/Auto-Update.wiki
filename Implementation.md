### Implementation

This section will cover how to use the scripts and integrate into Jamf Pro with JSS Importer.

Once you create the policies, you can start using them by filling out the positional parameters for the Python code.  

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/app_quitter.png)

Both scripts use the same logic, with the only difference being the `silent_update.py` just checks if the application is running and will execute the main policy if the app is not running, and silently exits if the app is running.

If you simply fill out the info in the parameters the script takes care of the rest.  If you are not sure how to get a bundle ID of an app, here is a simple way to find it.

```
# use mdls to get the bundle ID of Firefox
mdls -name kMDItemCFBundleIdentifier /Applications/Firefox.app/
kMDItemCFBundleIdentifier = "org.mozilla.firefox"
```

In the above command we know that `org.mozilla.firefox` is the bundle ID for Firefox, and we can use this in the script.  In the event that a developer changes the bundle ID you can simply feed the code multiple bundle IDs separated by comma. It is very rare that this happens, and bundle IDs are unique, but there have been a few cases where the developer of an application has decided to change the bundle ID.

If you are going to prompt, you will also want to customize the verbiage in the script to display the exact text you want.  Here go some prompt examples from my workflows:

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/Screen%20Shot%202019-06-19%20at%201.54.34%20PM.png)

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/Screen%20Shot%202019-06-19%20at%201.56.52%20PM.png)

Essentially, for every app you wish to automatically patch you will need to create this policy chain for.  The script is reusable and just needs the positional parameters filled out.
