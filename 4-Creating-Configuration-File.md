# Creating Baseline Configuration Plist File

There are several ways to create the configuration plist file for Baseline. I will detail how to create a plist-style configuration file using iMazing Profile Editor.

Note: There is an example *BaselineConfigWorkflow1.mobileconfig.zip* file you can download and use as a starting point to save time. More information about doing that at the end of this section.

## Creating Plist Configuration File – iMazing Profile Editor Export Method
https://github.com/user-attachments/assets/fbf29919-15af-4ce9-b82a-7ca4e504ca5f


If you want to use a plist file to configure Baseline, you will need to deliver a file called "BaselineConfig.plist" to the `/usr/local/Baseline/` folder. The easiest way to create the file is using iMazing Profile Editor to create a configuration profile and export it as a plist. I will detail those steps below.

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
|**Icon** |*/usr/local/Baseline/Icons/Settings-Gear.png*|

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

You can save a bit of time and use the *BaselineConfig.mobileconfig.zip* file as a starting point. Do the following to make use of the template file:

1. Download the [*BaselineConfigWorkflow1.mobileconfig.zip*](https://github.com/mpermann/DEPNotify-to-Baseline/raw/main/Sample%20Files/BaselineConfigWorkflow1.mobileconfig.zip) file.
2. If the file doesn't automatically uncompress itself, double-click it to manually do it.
3. Open the iMazing Profile Editor and go to the **File** menu and choose "*Open*" and then locate and select the *BaselineConfigWorkflow1.mobileconfig* and click the **Open** button.
4. Click on the Baseline by Second Son Consulting on the left side to view and edit the payload.
5. Under the **Scripts** section, click once on the _Rosetta_ example and click the **-** button to remove it.
6. Under the **Scripts** section, click the **+** button to add an item.
7. Enter the Jamf Pro policy information you recorded earlier in the example table.
8. Repeat steps 6 and 7 for each Jamf policy you want to run. Change the **Display Name**, **Arguments** and **Icon** values to appropriate settings for each policy.
9. Save the profile.
10. Go to the **Payload** menu and choose "*Export Configuration Payload as Plist*" to export the configuration as a plist file.
11. Name the file "*BaselineConfig.plist*" and choose a location to save it and click the **Export** button.
