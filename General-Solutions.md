## General Solutions
Here you can find general solutions for known problems that can be solved easily by going through the steps below.<br>
If you have an issue, that is not listed below, ask for help in the comment section on the official download pages.

> [!NOTE]
> You can find the <code>UnitedCallouts.ini</code> in <code>GTA5 main directory / plugins / LSPDFR / UnitedCallouts /</code>.

#
* <b>Unable to Enter Buildings During a Callout</b><br>
If you are unable to enter a building while playing a callout, you must install Enable All Interiors, which is linked in the <code>UnitedCallouts.ini</code> file and on the official download page. If you prefer not to use this plugin, you can disable all callouts that require interior access by setting the corresponding options to <code>false</code> in the configuration file.<br><br>
Callouts that use interiors for their scenarios are disabled by default. Any other third-party plugin that allows you to enter buildings will also work.<br>

* <b>Unable to Start a Specific Callout Using Callout Manager</b><br>
If you are unable to start a specific callout via the console or a third-party plugin such as Callout Manager, please check the <code>UnitedCallouts.ini</code> configuration file.<br>
The callout may be set to <code>false</code> in the configuration.<br><br>
All callouts will appear in-game regardless of their enabled state; however, a callout must be set to true in order to be started manually or via external plugins.

* <b>Error: “Assembly UnitedCallouts.dll Does Not Have the Required Plugin Attribute”</b><br>
If this error appears in your log file, UnitedCallouts has been installed in an incorrect directory.<br>
Please ensure that the plugin is installed in the following path: <code>GTAV main directory / plugins / LSPDFR /</code><br><br>
If the <code>LSPDFR</code> folder does not exist, create it manually inside the <code>plugins</code> directory.

* <b>Update Notification Appears Despite Using the Latest Version</b><br>
UnitedCallouts includes an automatic version detection system that checks for updates on the official [lcpdfr.com](https://lcpdfr.com/) download page each time the plugin is loaded.<br><br>
If a new build has been uploaded but is still under manual approval or the version number has not yet been updated, the update notification may continue to appear. In this case, you can safely continue using your current version. Once the version number is updated on the download page, the notification will stop automatically.

* <b>Error After Accepting a Callout: Backup Configuration File Issue</b><br>
If you receive an error related to the backup configuration file after accepting a callout, there is an issue with the AI backup feature.<br>
UnitedCallouts includes an AI response system to provide additional units for certain callouts, enhancing realism.<br>
To resolve this issue, open the <code>UnitedCallouts.ini</code> file and set: <code>ActivateAIBackup = false</code><br><br>
This will disable the AI backup feature and prevent the error from occurring.
