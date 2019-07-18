### AutoPKG

You can integrate [AutoPKG](https://github.com/autopkg/autopkg) or [AutoPKGr](https://github.com/lindegroup/autopkgr) to help automate this process, along with the [JSS Importer](https://github.com/jssimporter/JSSImporter) to automatically build some of the policy objects and upload the package into your jamf infrastructure.  

In AutoPKG you can create what is called an override, which allows you to add actions to a recipe job.  Here is an example of what the override will look like in code:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Identifier</key>
	<string>local.override.jss.ZoomIT</string>
	<key>Input</key>
	<dict>
		<key>CATEGORY</key>
		<string>Autopkgr</string>
		<key>GROUP_NAME</key>
		<string>%NAME%-update-smart</string>
		<key>GROUP_TEMPLATE</key>
		<string>SmartGroupTemplateAutopatch.xml</string>
		<key>NAME</key>
		<string>zoom.us</string>
		<key>POLICY_CATEGORY</key>
		<string>Autopkgr</string>
		<key>POLICY_TEMPLATE</key>
		<string>PolicyTemplateAutopatch.xml</string>
		<key>SELF_SERVICE_DESCRIPTION</key>
		<string>The Zoom app provides cloud-hosted video conferencing, plus online meetings and group messaging.</string>
		<key>SELF_SERVICE_ICON</key>
		<string>Zoom.png</string>
	</dict>
```

The above text is just the override part, below that you will see the parent recipe information.  JSS Importer uses the override info to modify the jamf pro server to create or modify these items.  Notice that in the plist contents there are two XML files called, `PolicyTemplateAutopatch.xml` and `SmartGroupTemplateAutopatch.xml`.  These files must exist in your overrides folder, or in the recipe folder itself.  They will read in my specific templates to create both a policy and a single smart group, those templates in the repo, but here they are as well for documentation purposes.

```
<computer_group>
    <name>%group_name%</name>
    <is_smart>true</is_smart>
    <criteria>
        <criterion>
            <name>Application Title</name>
            <priority>0</priority>
            <and_or>and</and_or>
            <search_type>is</search_type>
            <value>%JSS_INVENTORY_NAME%</value>
        </criterion>
        <criterion>
            <name>Application Version</name>
            <priority>1</priority>
            <and_or>and</and_or>
            <search_type>is not</search_type>
            <value>%VERSION%</value>
        </criterion>
    </criteria>
</computer_group>
```
In the above notice that it is creating a Smart Group based on Application Name, Application Version, and sets the logic to add all devices that are not the version you just built in AutoPKG.  This smart group is used for scope in all the policies besides the main policy.   So the Self Service policies, the silent patch policy, and the app quitter policy all use this smart group to automatically install against.

```
<policy>
    <general>
        <name>Install Latest %PROD_NAME%</name>
        <enabled>True</enabled>
        <frequency>Ongoing</frequency>
        <category>
            <name>%POLICY_CATEGORY%</name>
        </category>
        <trigger_other>autoupdate-%PROD_NAME%</trigger_other>
    </general>
    <scope>
        <all_computers>true</all_computers>
    </scope>
    <package_configuration>
        <!--Package added by JSSImporter-->
    </package_configuration>
    <scripts>
        <!--Scripts added by JSSImporter-->
    </scripts>
    <maintenance>
        <recon>true</recon>
    </maintenance>
</policy>
```

This is the policy template and the important things to know about this is that it scopes the main policy to all computers and it also has a recon tied to it, so it will update inventory and remove any computer that completes this policy from the smart group that is also created by application version.  All of your other static policies will call this one in the Python code.