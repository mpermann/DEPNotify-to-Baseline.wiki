# Creating Baseline Configuration Profile

There are a couple ways to create the configuration profile for Baseline. I will detail both methods for creating the configuration profile

1. Use a custom JSON file uploaded into Jamf Pro for creating the profile.
2. Use iMazing Profile Editor to create a plist file that can be uploaded to Jamf Pro to create the profile.

Note: You will want to make sure the profile is delivered as soon as possible. Baseline has a 600 second timeout value on finding a valid configuration file. For method two above, there is an example *BaselineConfig.mobileconfig.zip* file you can download and use as a starting point to save time. More information about doing that at the end of this section.


## Creating Configuration Profile – Jamf Pro JSON Method
https://github.com/user-attachments/assets/ef99d7b1-ac2e-4937-ac00-152de5a5f1dc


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
|**Display Name**|*Branding-Customizations*|
|**Script Path**|*Enter the public URL to the Branding-Customizations.sh you recorded earlier*|

13. Under the **InitialScripts** section, click the **Add Item** button.
14. Under Item 2, click the **Add/Remove properties** button.
15. Uncheck the *MD5* and *Arguments* options then click the **Apply** button.
16. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Register Your Mac*|
|**Script Path**|*/usr/local/Baseline/Scripts/Registration.sh*|

17. Under the **Scripts** section, click the **Add Item** button.
18. Under Item 1, click the **Add/Remove properties** button.
19. Uncheck the *MD5* and *Subtitle* options then click the **Apply** button.
20. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Rosetta*|
|**Script Path**|*/usr/local/bin/jamf*|
|**Arguments** |*policy -event install-rosetta*|
|**Icon*** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

21. Repeat steps 17 through 20 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
22. Change the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Show Progress Bar**|*true*|
|**Show Display Names on Progress Bar**|*true*|
|**Reinstall SwiftDialog**|*true*|
|**Verbose Jamf Items**|*true*|

23. Change the **Dialog List Window Options** value to:

*--title "Installing Required Applications" --message "This may take a few minutes..." --icon "/Library/Application Support/Dialog/Dialog.png"*

24. Change the **Dialog Success Window Options** value to:

*--title "Required Application Install Completed" --message "Installation Complete. Restarting Your Mac." --icon "/Library/Application Support/Dialog/Dialog.png"*

25. Change the **Dialog Failure Window Options** value to:

*--title "Something Went Wrong" --message "Please Contact the IT Department" --icon "/Library/Application Support/Dialog/Dialog.png"*

26. Set the **Scope** > **Targets** to an appropriate value.
27. Click the **Save** button to save and close the profile.


## Creating Configuration Profile – iMazing Profile Editor Plist Upload Method
https://github.com/user-attachments/assets/bac6a1f6-1d6f-4754-827e-256a6081ae76

1. Download [iMazing Profile Editor](https://imazing.com/profile-editor), install it in your Applications folder and launch the app.
2. On the General panel, enter BaselineConfig for the Name of the profile.
3. Because we will be exporting the configuration profile as a plist file, we don't need to enter any other information on the General panel.
4. On the left side-panel, scroll down about half way and locate and click on the "*Baseline by Second Son Consulting*" and click the **Add Configuration Payload** button to add the Baseline payload.
5. Under the **InitialScripts** section, click the **+** button to add an item.
6. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Branding-Customizations*|
|**Script Path**|*Enter the public URL to the Branding-Customizations.sh you recorded earlier*|

7. Under the **InitialScripts** section, click the **+** button to add an item.
8. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Register Your Mac*|
|**Script Path**|*/usr/local/Baseline/Scripts/Registration.sh*|

9. Under the **Scripts** section, click the **+** button to add an item.
10. Enter the following values for the specific items:

|**Item**|**Value**|
| :- | :- |
|**Display Name**|*Rosetta*|
|**Script Path**|*/usr/local/bin/jamf*|
|**Arguments** |*policy -event install-rosetta*|
|**Icon*** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

11. Repeat steps 9 and 10 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
12. Enable the following items by putting a checkmark in the box next to the item name: *Show Progress Bar*, *Show Display Names on Progress Bar*, *Reinstall SwiftDialog*, and *Verbose Jamf Items*.
13. Change the **Dialog List Window Options** value to:

*--title "Installing Required Applications" --message "This may take a few minutes..." --icon "/Library/Application Support/Dialog/Dialog.png"*

14. Change the **Dialog Success Window Options** value to:

*--title "Required Application Install Completed" --message "Installation Complete. Restarting Your Mac." --icon "/Library/Application Support/Dialog/Dialog.png"*

15. Change the **Dialog Failure Window Options** value to:

*--title "Something Went Wrong" --message "Please Contact the IT Department" --icon "/Library/Application Support/Dialog/Dialog.png"*

16. Save the profile using "*BaselineConfig.mobileconfig*" for the name.
17. Go to the **Payload** menu and choose "*Export Configuration Payload as Plist*" to export the configuration as a plist file.
18. Name the file "*BaselineConfig.plist*" and choose a location to save it and click the **Export** button.
19. Go to your Jamf Pro dashboard and click on **Computers** > **Configuration Profiles** > **New** to create a new profile.
20. Give your profile a name (I'll use *Baseline ADE Setup* for this example) and optionally a description (I'll use *Baseline configuration for ADE set up of computer.* for this example), and category. Make sure the **Level** is set as *Computer Level* with *Install Automatically* as the **Distribution Method**.
21. Click the **Application & Custom Settings** payload and choose **Upload** and click the **Add** button.
22. Enter *com.secondsonconsulting.baseline* for the **Preference Domain**.
23. Click the **Upload** button and locate and select the "*BaselineConfig.plist*" created earlier and click the Upload button.
24. Set the **Scope** > **Targets** to an appropriate value.
25. Click the **Save** button to save and close the profile.

\*Note: You can't upload the *BaselineConfig.mobileconfig* file created above to Jamf Pro unless it's signed first as it won't be properly interpreted.


## Using Sample Template File

For the iMazing Profile Editor method above, you can save a bit of time and use the *BaselineConfigWorkflow2.mobileconfig.zip* file as a starting point. Do the following to make use of the template file:

1. Download the [*BaselineConfigWorkflow2.mobileconfig.zip*](https://github.com/mpermann/DEPNotify-to-Baseline/raw/main/Sample%20Files/BaselineConfigWorkflow2.mobileconfig.zip) file.
2. If the file doesn't automatically uncompress itself, double-click it to manually do it.
3. Open the iMazing Profile Editor and go to the **File** menu and choose "*Open*" and then locate and select the *BaselineConfigWorkflow2.mobileconfig* and click the **Open** button.
4. Click on the Baseline by Second Son Consulting on the left side to view and edit the payload.
5. Under the **InitialScripts** section, click once on the _Branding-Customizations_ example and change the URL in **Script Path** to the public URL of the *Branding-Customizations.sh* script you recorded earlier.
6. Under the **Scripts** section, click once on the _Rosetta_ example and click the **-** button to remove it.
7. Under the **Scripts** section, click the **+** button to add an item.
8. Enter the Jamf Pro policy information you recorded earlier in the example table.
9. Repeat steps 7 and 8 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
10. Go to the **Payload** menu and choose "*Export Configuration Payload as Plist*" to export the configuration as a plist file.
11. Name the file "*BaselineConfig.plist*" and choose a location to save it and click the **Export** button.
12. Go to your Jamf Pro dashboard and click on **Computers** > **Configuration Profiles** > **New** to create a new profile.
13. Give your profile a name (I'll use *Baseline ADE Setup* for this example) and optionally a description (I'll use *Baseline configuration for ADE set up of computer.* for this example), and category. Make sure the **Level** is set as *Computer Level* with *Install Automatically* as the **Distribution Method**.
14. Click the **Application & Custom Settings** payload and choose **Upload** and click the **Add** button.
15. Enter *com.secondsonconsulting.baseline* for the **Preference Domain**.
16. Click the **Upload** button and locate and select the "*BaselineConfig.plist*" created earlier and click the Upload button.
17. Set the **Scope** > **Targets** to an appropriate value.
18. Click the **Save** button to save and close the profile.
