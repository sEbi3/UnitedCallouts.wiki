# General Solutions
Here you can find general solutions for known problems that can be solved easily by going through the steps below.<br>
If you have an issue, that is not listed below, ask for help in the comment section on the official download pages.

> [!NOTE]
> You can find the <code>UnitedCallouts.ini</code> in <code>GTA5 main directory / plugins / LSPDFR / UnitedCallouts /</code>.

#
* <b>I can't get inside a building while I am playing a callout.</b><br>
If you can't get inside a building, you need to install <code>Enable All Interiors</code> <i>(Or any other third-party plugin that allows you to enter interiors.)</i> which is linked in the <code>UnitedCallouts.ini.</code> or on the official download pages.<br>
If you don't want to use it, set the callouts that uses interiors to <code>false</code> in the configuration. <i>(These callouts are set to false by default.)</i><br>

* <b>I am using "Callout Manager" and I can't start a specific callout?</b><br>
If you can't start a specific callout via the console or a third party plugin like Callout Manager, you'll have to check the <code>UnitedCallouts.ini.</code><br>
These callouts might be set to <code>false</code> in the configuration file. All callouts appear in game regardless of whether they are set to true or false.<br> To get these callouts to work you have to set the callouts to <code>true</code>.<br>

* <b>Assembly UnitedCallouts.dll does not have the required Plugin attribute.</b><br>
If you have this error in your log, you've installed UnitedCallouts in the wrong path. Make sure that UnitedCallouts is in <code>GTA 5 main directory / plugins / LSPDFR</code>.<br>
If you don't have a "LSPDFR" folder, create one in <code>GTA 5 main directory / plugins /</code>.

* <b>I'm on the latest build of UnitedCallouts but I still get a notification that tells me to update.</b><br>
UnitedCallouts version detecting system is always checking for a new update on the [lcpdfr.com](lcpdfr.com) download page after the plugin has been loaded in game.<br>
If a new build has been uploaded, it might be under manual approval or the version number wasn't updated yet. In this case you can play your current UnitedCallouts build without any issues. If the version was updated on the download page, it automatically stops sending you a notification.

* <b>When I try to play a callout I get the following error: There's an issue with the backup configuration file.</b><br>
If you get this error when you've accepted a callout, there's an issue with the backup configuration file. UnitedCallouts has an AI responding feature in order to let the Player not responding alone to certain callouts for more realism. To fix this error, go into the <code>UnitedCallouts.ini</code> and set <code>ActivateAIBackup = true</code> to <code>false</code>.
