# Creating Baseline Configuration

There are several ways to create the configuration file for Baseline. I will detail three methods for creating the configuration file. Two methods with show how to create a configuration profile and one method with show how to create a plist-style configuration file you deploy with an installer package.

1. Use a custom JSON [file](https://github.com/Jamf-Custom-Profile-Schemas/ProfileManifestsMirror/blob/main/manifests/ManagedPreferencesApplications/com.secondsonconsulting.baseline.json) uploaded into Jamf Pro for creating the profile.
2. Use [iMazing Profile Editor](https://imazing.com/profile-editor) to create a plist file that can be uploaded to Jamf Pro to create the profile.
3. Use [iMazing Profile Editor](https://imazing.com/profile-editor) to create a plist file, but without the need to upload it to Jamf Pro.

Note: If you use a configuration profile, you will want to make sure the profile is delivered as soon as possible. Baseline has a 600 second timeout value on finding a valid configuration file. For methods two and three above, there is an example *BaselineConfig.mobileconfig.zip* file you can download and use as a starting point to save time. More information about doing that at the end of this section.


## Creating Configuration Profile – Jamf Pro JSON Method– video of process

1. Download the Jamf JSON [file](https://github.com/Jamf-Custom-Profile-Schemas/ProfileManifestsMirror/blob/main/manifests/ManagedPreferencesApplications/com.secondsonconsulting.baseline.json) to your computer.
2. Go to your Jamf Pro dashboard and click on **Computers** > **Configuration Profiles** > **New** to create a new profile.
3. Give your profile a name (I'll use *Baseline ADE Setup* for this example) and optionally a description (I'll use *Baseline configuration for ADE set up of computer.* for this example), and category. Make sure the **Level** is set as *Computer Level* with *Install Automatically* as the **Distribution Method**.
4. Click the **Application & Custom Settings** payload and choose **External Applications** and click the **Add** button.
5. Change the **Source** drop down to *Custom Schema*.
6. Enter *com.secondsonconsulting.baseline* for the **Preference Domain**.
7. Click the **Add Schema** button, then click the **Upload** button and select the previously downloaded JSON schema. Click the **Save** button to close the Custom JSON Schema window.
8. Now we need to add **InitialScripts** and **Scripts** items to configure the Baseline workflow.
9. Under the **InitialScripts** section, click the **Add Item** button.
10. Under Item 1, click the **Add/Remove properties** button.
11. Uncheck the *MD5* and *Arguments* options then click the **Apply** button.
12. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Register Your Mac*|
|**Script Path**|*/usr/local/Baseline/Scripts/Registration.sh*|

13. Under the **Scripts** section, click the **Add Item** button.
14. Under Item 1, click the **Add/Remove properties** button.
15. Uncheck the *MD5* and *Subtitle* options then click the **Apply** button.
16. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Rosetta*|
|**Script Path**|*/usr/local/bin/jamf*|
|**Arguments** |*policy -event install-rosetta*|
|**Icon*** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

17. Repeat steps 13 through 16 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
18. Change the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Show Progress Bar**|*true*|
|**Show Display Names on Progress Bar**|*true*|
|**Reinstall SwiftDialog**|*true*|
|**Verbose Jamf Items**|*true*.|

19. Change the **Dialog List Window Options** value to:

*--title "Installing Required Applications" --message "This may take a few minutes..." --icon "/Library/Application Support/Dialog/Dialog.png"*

20. Change the **Dialog Success Window Options** value to:

*--title "Required Application Install Completed" --message "Installation Complete. Restarting Your Mac." --icon "/Library/Application Support/Dialog/Dialog.png"*

21. Change the **Dialog Failure Window Options** value to:

*--title "Something Went Wrong" --message "Please Contact the IT Department" --icon "/Library/Application Support/Dialog/Dialog.png"*

22. Set the **Scope** > **Targets** to an appropriate value.
23. Click the **Save** button to save and close the profile.


## Creating Configuration Profile – iMazing Profile Editor Plist Upload Method – video of process

1. Download [iMazing Profile Editor](https://imazing.com/profile-editor), install it in your Applications folder and launch the app.
2. On the General panel, enter BaselineConfig for the Name of the profile.
3. Because we will be exporting the configuration profile as a plist file, we don't need to enter any other information on the General panel.
4. On the left side-panel, scroll down about half way and locate and click on the "*Baseline by Second Son Consulting*" and click the **Add Configuration Payload** button to add the Baseline payload.
5. Under the **InitialScripts** section, click the **+** button to add an item.
6. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Register Your Mac*|
|**Script Path**|*/usr/local/Baseline/Scripts/Registration.sh*|

7. Under the **Scripts** section, click the **+** button to add an item.
8. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Rosetta*|
|**Script Path**|*/usr/local/bin/jamf*|
|**Arguments** |*policy -event install-rosetta*|
|**Icon*** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

9. Repeat steps 7 and 8 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
10. Enable the following items by putting a checkmark in the box next to the item name: *Show Progress Bar*, *Show Display Names on Progress Bar*, *Reinstall SwiftDialog*, and *Verbose Jamf Items*.
11. Change the **Dialog List Window Options** value to:

*--title "Installing Required Applications" --message "This may take a few minutes..." --icon "/Library/Application Support/Dialog/Dialog.png"*

12. Change the **Dialog Success Window Options** value to:

*--title "Required Application Install Completed" --message "Installation Complete. Restarting Your Mac." --icon "/Library/Application Support/Dialog/Dialog.png"*

13. Change the **Dialog Failure Window Options** value to:

*--title "Something Went Wrong" --message "Please Contact the IT Department" --icon "/Library/Application Support/Dialog/Dialog.png"*

14. Save the profile using "*BaselineConfig.mobileconfig*" for the name.
15. Go to the **Payload** menu and choose "*Export Configuration Payload as Plist*" to export the configuration as a plist file.
16. Name the file "*BaselineConfig.plist*" and choose a location to save it and click the **Export** button.
17. Go to your Jamf Pro dashboard and click on **Computers** > **Configuration Profiles** > **New** to create a new profile.
18. Give your profile a name (I'll use *Baseline ADE Setup* for this example) and optionally a description (I'll use *Baseline configuration for ADE set up of computer.* for this example), and category. Make sure the **Level** is set as *Computer Level* with *Install Automatically* as the **Distribution Method**.
19. Click the **Application & Custom Settings** payload and choose **Upload** and click the **Add** button.
20. Enter *com.secondsonconsulting.baseline* for the **Preference Domain**.
21. Click the **Upload** button and locate and select the "*BaselineConfig.plist*" created earlier and click the Upload button.
22. Set the **Scope** > **Targets** to an appropriate value.
23. Click the **Save** button to save and close the profile.

\*Note: You can't upload the *BaselineConfig.mobileconfig* file created above to Jamf Pro unless it's signed first as it won't be properly interpreted.


## Creating Plist Configuration File – iMazing Profile Editor Export Method – video of process

If you want to use a plist file to configure Baseline, you will need to deliver a file called "BaselineConfig.plist" to the /usr/local/Baseline folder. The easiest way to create the file is using [iMazing Profile Editor](https://imazing.com/profile-editor) to create a profile and export it as a plist. I will detail those steps below. \*Note: The plist file created using the method below can also be uploaded to a configuration profile under the **Application & Custom Settings > Upload** payload. You can't upload the *BaselineConfig.mobileconfig* file created below to Jamf Pro unless it's signed first as it won't be properly interpreted.

1. Download [iMazing Profile Editor](https://imazing.com/profile-editor), install it in your Applications folder and launch the app.
2. On the General panel, enter BaselineConfig for the Name of the profile.
3. Because we will be exporting the configuration profile as a plist file, we don't need to enter any other information on the General panel.
4. On the left side-panel, scroll down about half way and locate and click on the "*Baseline by Second Son Consulting*" and click the **Add Configuration Payload** button to add the Baseline payload.
5. Under the **InitialScripts** section, click the **+** button to add an item.
6. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Register Your Mac*|
|**Script Path**|*/usr/local/Baseline/Scripts/Registration.sh*|

7. Under the **Scripts** section, click the **+** button to add an item.
8. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Rosetta*|
|**Script Path**|*/usr/local/bin/jamf*|
|**Arguments** |*policy -event install-rosetta*|
|**Icon*** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

9. Repeat steps 7 and 8 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
10. Enable the following items by putting a checkmark in the box next to the item name: *Show Progress Bar*, *Show Display Names on Progress Bar*, *Reinstall SwiftDialog*, and *Verbose Jamf Items*.
11. Change the **Dialog List Window Options** value to:
12. *--title "Installing Required Applications" --message "This may take a few minutes..." --icon "/Library/Application Support/Dialog/Dialog.png"*
13. Change the **Dialog Success Window Options** value to:
14. *--title "Required Application Install Completed" --message "Installation Complete. Restarting Your Mac." --icon "/Library/Application Support/Dialog/Dialog.png"*
15. Change the **Dialog Failure Window Options** value to:
16. *--title "Something Went Wrong" --message "Please Contact the IT Department" --icon "/Library/Application Support/Dialog/Dialog.png"*
17. Save the profile using "*BaselineConfig.mobileconfig*" for the name.
18. Go to the **Payload** menu and choose "*Export Configuration Payload as Plist*" to export the configuration as a plist file.
19. Name the file "*BaselineConfig.plist*" and choose a location to save it and click the **Export** button.

Note: The "*BaselineConfig.plist*" file will be part of the *Baseline-Custom.pkg* package you will create.


## Using Sample Template File

For the two iMazing Profile Editor methods above, you can save a bit of time and use the *BaselineConfig.mobileconfig.zip* file as a starting point for those two methods. Do the following to make use of the template file:

1. Download the *BaselineConfig.mobileconfig.zip* file.
2. If the file doesn't automatically uncompress itself, double-click it to manually do it.
3. Open the iMazing Profile Editor and go to the **File** menu and choose "*Open*" and then locate and select the *BaselineConfig.mobileconfig* and click the **Open** button.
4. Click on the Baseline by Second Son Consulting on the left side to view and edit the payload.
