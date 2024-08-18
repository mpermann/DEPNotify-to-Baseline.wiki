# Creating Baseline-Branding-Customizations.pkg Package

There are several ways to create the required installer package. I will be using WhiteBox's Packages application to build the package. This package does not need to be signed but will need to be hosted on an https site. There is a *Branding-Customizations.sh* script, that will also need to be hosted on an https site, that will be used to download and install the *Baseline-Branding-Customizations.pkg*. This package will be used with a Baseline configuration delivered with a configuration profile.

Note: There is an example *Baseline-Branding-Customizations.zip* file you can download and use as a starting point to save time. More information about doing that at the end of this section.



## Creating Branding and Customization Package Manually

1. Download WhiteBox's Packages application from [here](http://s.sudre.free.fr/Software/files/Packages.dmg) to use to create a branding and customization package.
2. Install the Packages application in your Applications folder and launch the app.
3. Be sure to choose *Distribution Package* and click the **Next** button.
4. Name your project *Baseline-Branding-Customizations* and click the **Next** button. By default, your project will be saved in the root level of your home directory. You can change that if you wish.
5. Click on the *Baseline-Branding-Customizations* package listed in the sidebar.
6. On the **Settings** tab, change the package *Identifier* value to an appropriate value. Using the reverse of your company email domain is a good option. I will be using *com.permannentcc.Baseline-Branding-Customizations* as the value for this example.
7. Click the **Payload** tab then in the **Contents** section right-click on the root level storage icon and choose *Show Hidden Folders* from the pop-up menu. This will allow you to be able to see the hidden folders of the filesystem.
8. Now you need to add the following folders and files to the project. To add an item, right-click on the destination path and choose either *New Folder* or *Add Files* from the pop-up menu. The files you add will come from this project and your own branding and icon files you've created. Be sure to use your customized files where appropriate.

|**Item to Add**|**Name of Item**|**Destination Path**|**Permissions on Added Item**|
| :- | :- | :- | :- |
|folder|*Dialog*|*/Library/Application Support/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*Dialog.png*|*/Library/Application Support/Dialog/*|<p>Owner:  root     - Read</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*eula.md*|*/Users/Shared/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|folder|*Baseline*|*/usr/local/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|folder|*Icons*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|File|*BannerImage.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*Logo.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*Settings-Gear.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|folder|*Packages*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|folder|*Scripts*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*Registration.sh*|*/usr/local/Baseline/Scripts*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|

The *Logo.png*, *Dialog.png* and *BannerImage.png* files are your branding logos. *Logo.png* and *Dialog.png* should be 1024 by 1024 pixels in size. The *Logo.png* file is used by Baseline to brand its SwiftDialog windows. The *Dialog.png* file is used by SwiftDialog to brand its system notifications. The *BannerImage.png* file, with an optimal size of 700 by 150 pixels, is used during the “Register Your Mac” registration portion to brand the larger SwiftDialog windows. The *eula.md* file is a markdown formatted file with your organization's end user license agreement.


## Using Sample Template File

You can save a bit of time and use the sample file as a starting point. The *Baseline-Branding-Customizations.zip* file contains the Packages project file along with all the additional files needed to build the package. All the permissions are properly set on the files as well. Do the following to make use of the file:

1. Download the [*Baseline-Branding-Customizations.zip*](https://github.com/mpermann/DEPNotify-to-Baseline/raw/main/Sample%20Files/Baseline-Branding-Customizations.zip) file to use as a starting point.
2. If the file doesn't automatically uncompress itself, double-click it to manually do it.
3. You ***MUST*** move the uncompressed folder to `/Users/Shared/` for everything to work correctly. Move the uncompressed folder named "Baseline-Branding-Customizations" to `/Users/Shared/` on your drive.
4. You'll find the Packages project file located inside the folder you moved. The path to the project file is `/Users/Shared/Baseline-Branding-Customizations/Baseline-Branding-Customizations.pkgproj`.
5. Open the Packages application and click the **Cancel** button when the "New Project" screen appears.
6. Go to the **File** menu and choose "Open" and navigate to the appropriate path as referenced in step 4 and select the appropriate file and click the **Open** button.
7. You'll need to adjust the package identifier by going to **Sidebar** > **Baseline-Branding-Customizations** > **Settings** > **Identifier** and changing it to a value appropriate for your organization.
8. Now you can click on the Payload tab to begin replacing the provided example files with ones you've created yourself. You will also need to modify the *Registration.sh* script. Check out the "[Registration.sh Modifications](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/2-Customizing-Scripts#registrationsh-modifications)" section for further details on what you may need to modify in the *Registration.sh* script. Things you want to change include:
   1. Branding logos:
      1. `/Library/Application Support/Dialog/Dialog.png` - keep the same name for your replacement of the *Dialog.png* file
      1. `/usr/local/Baseline/Icons/Logo.png` - keep the same name for your replacement of the *Logo.png* file
      1. `/usr/local/Baseline/Icons/BannerImage.png` - keep the same name for your replacement of the BannerImage.png file
   1. EULA agreement:
      1. `/Users/Shared/eula.md` - keep the same name for your replacement of the eula.md file
   1. Application and policy icons:
      1. `/usr/local/Baseline/Icons/` - add your application and policy icons to this location
   1. Registration.sh script variable values to change:
      1. departmentList - list must match exactly the list of Departments in Jamf Pro
      1. buildingList - list must match exactly the list of Buildings in Jamf Pro
      1. setUpByList - list of choices for who set up the computer
      1. deployedList - list of choices for timeframe of device deployment
