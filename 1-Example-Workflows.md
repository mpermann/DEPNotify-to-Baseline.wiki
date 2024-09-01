# Workflow 1 - Custom Baseline package

Below are the steps needed to create workflow 1 which utilizes a custom created Baseline package with all the necessary assets for the workflow as part of the package. You will need all six of the tools listed earlier to create this workflow.

1. [Customize the *Registration.sh* script](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/2-Customizing-Scripts#registrationsh-modifications)
   1. Edit the *departmentList* and *buildingList* to match exactly the lists in your Jamf Pro server.
   1. If you intend to use the *setUpByList* and *deployedList* as per the example, modify those lists with values appropriate for your organization. If you want to collect different information, modify those parts as needed. If you don't need to collect additional information beyond tag number, computer name, department and building, you can remove those parts from the script. Note, you may need to modify the height of the *dialogRegistrationResponse* dialog due to the reduced amount of information displayed.
   1. Save the modified script and set it aside for later use.
2. [Create Baseline configuration plist file](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/4-Creating-Configuration-File#creating-baseline-configuration-plist-file)
   1. Create your configuration plist file manually or using the template file and set it aside for later use.
3. [Create your custom Baseline package](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/6-Creating-Custom-Baseline-Package#creating-baseline-custompkg-package)
   1. Create your *Baseline-Custom.pkg* installer package manually or using the template file.
   1. Upload your *Baseline-Custom.pkg* installer to Jamf Pro.
4. [Create Jamf Pro PreStage Enrollment](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/7-Creating-Jamf-PreStage-Enrollment#creating-a-prestage-enrollment-in-jamf-pro)
   1. Create your Jamf Pro PreStage Enrollment and select the *Baseline-Custom.pkg* installer package and assign devices to it.
5. Test the PreStage Enrollment to verify everything is working


# Workflow 2 - Standard Baseline package

Below are the steps needed to create workflow 2 which utilizes a standard Baseline package and publicly https hosted *Branding-Customizations.sh* script and *Baseline-Branding-Customizations.pkg* package with all the necessary assets for the workflow as part of the package. You will need tools 1, 2 and 6 listed earlier to create this workflow.

1. [Customize the *Registration.sh* script](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/2-Customizing-Scripts#registrationsh-modifications)
   1. Edit the *departmentList* and *buildingList* to match exactly the lists in your Jamf Pro server.
   1. If you intend to use the *setUpByList* and *deployedList* as per the example, modify those lists with values appropriate for your organization. If you want to collect different information, modify those parts as needed. If you don't need to collect additional information beyond tag number, computer name, department and building, you can remove those parts from the script. Note, you may need to modify the height of the *dialogRegistrationResponse* dialog due to the reduced amount of information displayed.
   1. Save the modified script and set it aside for later use.
2. [Customize the *Branding-Customizations.sh* script](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/2-Customizing-Scripts#branding-customizationssh-modifications)
   1. If you plan on using a name other than *Baseline-Branding-Customizations.pkg*, change the **customizationsPkgName** variable to match the name you use. Change the **hostUrl** variable to the URL you use to host your package.
   1. Upload and host your script on public https site.
   1. Record the URL to the your customizations script as you will need it later when setting up your configuration profile.
3. [Create your *Baseline-Branding-Customizations.pkg* package](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/5-Creating-Branding-and-Customizations-Package#creating-baseline-branding-customizationspkg-package)
   1. Create your *Baseline-Branding-Customizations.pkg* installer package manually or using the template file.
   1. Upload and host your *Baseline-Branding-Customizations.pkg* installer on a public https site.
4. [Create Baseline configuration profile](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/3-Creating-Configuration-File#creating-baseline-configuration-profile) and scope it appropriately in Jamf Pro.
   1. Create your configuration profile manually or using the template file.
   1. Be sure your configuration profile's first Initial Script is the *Branding-Customizations.sh* script.
5. [Create Jamf Pro PreStage Enrollment](https://github.com/mpermann/DEPNotify-to-Baseline/wiki/7-Creating-Jamf-PreStage-Enrollment#creating-a-prestage-enrollment-in-jamf-pro)
   1. Create your Jamf Pro PreStage Enrollment and add the standard Baseline installer package and assign devices to it.
6. Test the PreStage Enrollment to verify everything is working

