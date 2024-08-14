# Creating Installer Packages

There are several ways to create the required installer packages. I will be using WhiteBox's Packages application to build the packages. I will detail how to make three different packages that will serve different workflows you may want to use.

1. Package one (named Baseline-Custom.pkg in this document) will be a custom Baseline signed and notarized package containing Baseline, branding logos and icons and the registration script. This package will be used with a Baseline configuration delivered with a configuration profile.
2. Package two (named Baseline-Custom.pkg in this document) will be a custom Baseline signed and notarized package containing Baseline, branding logos and icons, registration script and configuration plist file. A configuration profile is not needed with this package.
3. Package three will be a branding and customization package (named *Baseline-Branding-Customizations.pkg* in this document). This package does not need to be signed but will need to be hosted on an https site. There is a *Branding-Customizations.sh* script, that will also need to be hosted on an https site, that will be used to download and install the *Baseline-Branding-Customizations.pkg*. This package will be used with a Baseline configuration delivered with a configuration profile.


## Creating Custom Baseline Package - Baseline-Custom.pkg - Package One and Two

1. Download WhiteBox's Packages application from [here](http://s.sudre.free.fr/Software/files/Packages.dmg) to use to create a custom Baseline package with organization branding.
2. Download a zip file of the latest version of the Baseline project from [here](https://github.com/SecondSonConsulting/Baseline/archive/refs/heads/main.zip). Uncompress the Baseline-main.zip file if it doesn't happen automatically.
3. Install the Packages application in your Applications folder and launch the app.
4. Be sure to choose *Distribution Package* and click the **Next** button.
5. Name your project *Baseline-Custom* and click the **Next** button. By default, your project will be saved in the root level of your home directory. You can change that if you wish.
6. Click on the *Baseline-Custom* package listed in the sidebar.
7. On the **Settings** tab, change the package *Identifier* value to an appropriate value. Using the reverse of your company email domain is a good option. I will be using *com.permannentcc.Baseline-Custom* as the value for this example.
8. Change the version number to match the version of Baseline you will be adding to your project. I will be using *2.2.1* as the value for this example.
9. Click the **Payload** tab then in the **Contents** section right-click on the root level storage icon and choose *Show Hidden Folders* from the pop-up menu. This will allow you to be able to see the hidden folders of the filesystem.
10. Now you need to add the following folders and files to the project. To add an item, right-click on the destination path and choose either *New Folder* or *Add Files* from the pop-up menu. The files you add will come from the Baseline-main.zip file, this project and your own branding and icon files you've created. If you are building the first package type detailed above, omit the *BaselineConfig.plist* file listed below. If you are building the second package type detailed above, include the *BaselineConfig.plist* file listed below. The presence or absence of that file is the only difference between package one and two.

|**Item to Add**|**Name of Item**|**Destination Path**|**Permissions on Added Item**|
| :- | :- | :- | :- |
|folder|*Dialog*|*/Library/Application Support/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*Dialog.png*|*/Library/Application Support/Dialog/*|<p>Owner:  root     - Read</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*eula.md*|*/Users/Shared/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|folder|*Baseline*|*/usr/local/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*Baseline.sh*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file \*see note below|*BaselineConfig.plist*|*/usr/local/Baseline/*|<p>Owner:  root     - Read</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|folder|*Icons*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*BannerImage.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*Logo.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|file|*Settings-Gear.png*|*/usr/local/Baseline/Icons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|
|folder|*Packages*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|folder|*Scripts*|*/usr/local/Baseline/*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*Registration.sh*|*/usr/local/Baseline/Scripts*|<p>Owner:  root     - Read Write Exec</p><p>Group:  wheel    - Read       Exec</p><p>Others: everyone - Read       Exec</p>|
|file|*com.secondsonconsulting.baseline.plist*|*/Library/LaunchDaemons/*|<p>Owner:  root     - Read Write</p><p>Group:  wheel    - Read</p><p>Others: everyone - Read</p>|

The *Logo.png*, *Dialog.png* and *BannerImage.png* files are your branding logos. *Logo.png* and *Dialog.png* should be 1024 by 1024 pixels in size. The *Logo.png* file is used by Baseline to brand its SwiftDialog windows. The *Dialog.png* file is used by SwiftDialog to brand its system notifications. The *BannerImage.png* file, with an optimal size of 700 by 150 pixels, is used during the “Register Your Mac” registration portion to brand the larger SwiftDialog windows.

\*The BaselineConfig.plist file is only needed if you don't plan on using a configuration profile to deliver the baseline configuration.

11. Click the **Scripts** tab and click the **Choose** button under pre-installation and select the file named *Baseline\_daemon-preinstall.*sh to select the pre-install script.
12. Click the **Choose** button under post-installation and select the file named *Baseline\_daemon-postinstall.sh* to select the post-install script.
13. Save your project and select the **Build** menu and choose *Build* to build your project.
14. Download the SD Notary app from [here](https://s3.amazonaws.com/latenightsw.com/SDNotary2-2.0-104.zip) and uncompress the SDNotary2-x.x-xxx.zip file if it doesn't happen automatically.
15. Copy the SD Notary 2 app to your Applications folder and launch the app. If you haven't already downloaded, installed and launched Xcode from the App Store, you will need to do that as well. You also need an Apple Developer signing certificate and select it in SD Notary 2 app to sign and notarize your Baseline-Custom.pkg file.
16. Click the **Submit** button and locate and choose the *Baseline-Custom.pkg* and click the **Open** button to start the signing and notarization process.
17. Once the signing and notarization process completes, you will find the new package in the Baseline-Custom - Notarized folder. You'll need to upload that package to your Jamf Pro instance for use in your PreStage Enrollment.


## Creating Branding and Customization Package - *Baseline-Branding-Customizations.pkg -* Package Three

1. Download WhiteBox's Packages application from [here](http://s.sudre.free.fr/Software/files/Packages.dmg) to use to create a branding and customization package.
2. Install the Packages application in your Applications folder and launch the app.
3. Be sure to choose *Distribution Package* and click the **Next** button.
4. Name your project *Baseline-Branding-Customizations* and click the **Next** button. By default, your project will be saved in the root level of your home directory. You can change that if you wish.
5. Click on the *Baseline-Branding-Customizations* package listed in the sidebar.
6. On the **Settings** tab, change the package *Identifier* value to an appropriate value. Using the reverse of your company email domain is a good option. I will be using *com.permannentcc.Baseline-Branding-Customizations* as the value for this example.
7. Click the **Payload** tab then in the **Contents** section right-click on the root level storage icon and choose *Show Hidden Folders* from the pop-up menu. This will allow you to be able to see the hidden folders of the filesystem.
8. Now you need to add the following folders and files to the project. To add an item, right-click on the destination path and choose either *New Folder* or *Add Files* from the pop-up menu. The files you add will come from this project and your own branding and icon files you've created.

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


## Using Sample Template Files

For the methods detailed above, you can save a bit of time and use the two sample files as a starting point for those methods. The *Baseline-Custom.zip* and the *Baseline-Branding-Customizations.zip* files contain the Packages project file along with all the additional files needed to build those packages. All the permissions are properly set on the files as well. Do the following to make use of the files:

1. Download the appropriate file you want to use as a starting point.
2. If the file doesn't automatically uncompress itself, double-click it to manually do it.
3. You ***MUST*** move the uncompressed folder to /Users/Shared/ for everything to work correctly.
   1. If you downloaded the *Baseline-Custom.zi*p file, move the uncompressed folder named "Baseline-Custom" to /Users/Shared/ on your drive.
   1. If you downloaded the *Baseline-Branding-Customizations.zip* file, move the uncompressed folder named "Baseline-Branding-Customizations" to /Users/Shared/ on your drive.
4. You'll find the Packages project file located inside the folder you moved.
   1. /Users/Shared/Baseline-Custom/Baseline-Custom.pkgproj is the path to the project file.
   1. /Users/Shared/Baseline-Branding-Customizations/Baseline-Branding-Customizations.pkgproj is the path to the project file.
5. Open the Packages application and click the **Cancel** button when the "New Project" screen appears.
6. Go to the **File** menu and choose "Open" and navigate to the appropriate path as referenced in step 4 and select the appropriate file and click the **Open** button.
7. You'll need to adjust the package identifier located in one of the following places:
   1. **Sidebar** > **Baseline-Custom** > **Settings** > **Identifier**
   1. **Sidebar** > **Baseline-Branding-Customizations** > **Settings** > **Identifier**
8. You may need to adjust the package version number located at:
   1. **Sidebar** > **Baseline-Custom** > **Settings** > **Version**
9. Now you can click on the Payload tab to begin replacing the provided example files with ones you've created yourself. You will also need to modify the Registration.sh script. Check out the "Customizing the Register Your Mac" section for further details on what you may need to modify in the Registration.sh script. Things you want to change include:
   1. Branding logos:
      1. /Library/Application Support/Dialog/Dialog.png - keep the same name for your replacement of the *Dialog.png* file
      1. /usr/local/Baseline/Icons/Logo.png - keep the same name for your replacement of the *Logo.png* file
      1. /usr/local/Baseline/Icons/BannerImage.png - keep the same name for your replacement of the BannerImage.png file
   1. EULA agreement:
      1. /Users/Shared/eula.md - keep the same name for your replacement of the eula.md file
   1. Application and policy icons:
      1. /usr/local/Baseline/Icons/ - add your application and policy icons to this location
   1. Registration.sh script variable values to change:
      1. departmentList - list must match exactly the list of Departments in Jamf Pro
      1. buildingList - list must match exactly the list of Buildings in Jamf Pro
      1. setUpByList - list of choices for who set up the computer
      1. deployedList - list of choices for timeframe of device deployment
