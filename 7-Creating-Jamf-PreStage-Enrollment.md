# Creating a PreStage Enrollment in Jamf Pro

You need to create a PreStage Enrollment in Jamf Pro and assign devices to it. You will add either a custom made, signed and notarized package or the standard Baseline package to the Enrollment Packages payload. Below are the basic steps needed to create a PreStage Enrollment. Note, you may want to choose different options than the ones shown in the example.

1. Go to your Jamf Pro dashboard and click on **Computers** > **PreStage Enrollment** > **New** to create a new PreStage Enrollment.
2. On the General panel, give your PreStage Enrollment a name, fill out any additional information and select any options that make sense for your enrollment workflow.
3. Click the **Account Settings** panel and click the **Configure** button to configure the settings. In this example, I will be using an LDAP authenticated enrollment process and will be using the “*Pre-fill primary account information*” option and choosing “*Device owner's details*” and “*Lock primary account information*” options. I have no need for a local administrator account, so I will not enable that option.
4. Click the **Configuration Profiles** panel and click the **Configure** button to configure the settings. Select the Baseline configuration profile created earlier.
5. If you have any Purchasing, Attachments, or Certificates options you need to set, you can click on those payloads and set the options you need. I won't be configuring any of those payloads in this example.
6. Click the **Enrollment Packages** panel and click the **Configure** button to configure the settings. Locate and select the “*Baseline-Custom.pkg*” file you uploaded earlier by clicking the **Add** button for that package. Select a distribution point that meets the requirements for deploying an enrollment package. Not all distribution points can deliver this type of package. Since I'm using an on-premise Jamf Pro server and an AWS CloudDP, I will be selecting “*Cloud Distribution Point (Amazon Web Services)*” to deploy my package.
7. Click the **Scope** panel and select the devices you want to deploy with this PreStage Enrollment.
8. Now click the **Save** button to save your PreStage Enrollment.
