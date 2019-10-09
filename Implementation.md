### Implementation

This section will cover how to use the scripts and integrate into Jamf Pro with JSS Importer.

### Quick Overview of the Static Policy chain
![overview](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/policy_overview.png)

>NOTE: Every app will have this policy chain, it is per an app. You could try to handle multiple but it is not designed nor is it supported with this code base

The above screen shot is the outline for the Firefox policy chain you will need to create, and which scripts go to which policies. This was designed as a build it once and forget about it concept, with all code being static and running with the same desired end result.  You will only need to fill out the positional parameters for each policy chain with the unique things for each policy.  Some parameters can be flipped on or off for special scenarios.  For example, a critical zero day RCE comes out and you might want to flip on the `FORCE` option to just force the patch. This is a bad UX and might cause other issues, but that option is there and it will be up to you and your Org to decide to use those options.  

Here is how you can do this conceptually:

**AutoPKG Category (main policy)** This is the main policy group that AutoPKG will feed into.  This is the only policy that JSS Importer will touch, the rest are static and built once with the static Python code.  This policy should be scoped to all devices, install the package, and run a recon

**Silent Patch Category** This policy chain is the silent patch script and scoped to the smart group that JSS Importer generates. The policy is set to ongoing and at check in.  If the app is not running, it will patch. If it is running it will exit.  Once an app is patched, it will call the main policy and install the app.  This policy will also call a `recon` and remove it from the scope so it will stop running at every check in.

**Weekly Prompt** this policy is the prompting policy.  You can choose any frequency you want really, the concept is we are going to actively prompt a user to quit and update an application.  This is also scoped to the smart group that JSS Importer creates, and runs the app quitter script in this repo.  More options and details below on how to configure this script

**Updates (Self Service)** this model uses an Updates Category in jamf Pro and uses the same configuration as the `Weekly Prompt` policy, with the only exception is that it is in self service.  This will only appear in Self Service if an update is available, as it is also tied to the same smart group all these policies are.  You may choose to present it in Self Service differently, but it is tied to the same smart group that JSS Importer creates and uses the app quitter script.

Once you create the policies, you can start using them by filling out the positional parameters for the Python code.  

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/app_quitter.png)

In the above screen shot you will notice the parameters filled out for the app quitter script.  This is how you can approach filling out the parameters for the app quitter:

Get the bundle ID
```
# use mdls to get the bundle ID of Firefox
mdls -name kMDItemCFBundleIdentifier /Applications/Firefox.app/
kMDItemCFBundleIdentifier = "org.mozilla.firefox"
```
> NOTE: Bundle ID, while unique can be changed, however the ObjC API this code uses will iterate through a NSArray, so you can supply multiple Bundle IDs and separate them by comma


In the above command we know that `org.mozilla.firefox` is the bundle ID for Firefox, and we can use this in the script.  In the event that a developer changes the bundle ID you can simply feed the code multiple bundle IDs separated by comma. It is very rare that this happens, and bundle IDs are unique, but there have been a few cases where the developer of an application has decided to change the bundle ID.

If you are going to prompt, you will also want to customize the verbiage in the script to display the exact text you want.  Here go some prompt examples from my workflows:

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/Screen%20Shot%202019-06-19%20at%201.54.34%20PM.png)

![](https://raw.githubusercontent.com/t-lark/Auto-Update/master/images/Screen%20Shot%202019-06-19%20at%201.56.52%20PM.png)

Essentially, for every app you wish to automatically patch you will need to create this policy chain for.  The script is reusable and just needs the positional parameters filled out.  There is a global variable in the script you will need to edit for this as the amount of text is probably too much for a parameter.  You'll need to edit this for the exact verbiage for what messages you wish to display.

After you put in your customization, the rest is just getting AutoPKG and JSS Importer to automate the main policy and that single Smart Group.  You can also use this static code policy chain with out AutoPKG + JSS Importer as well.
