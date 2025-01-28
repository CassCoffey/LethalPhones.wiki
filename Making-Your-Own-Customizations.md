# Project Setup
* Make a new HDRP project in [Unity 2022.3.9f1](https://unity.com/releases/editor/whats-new/2022.3.9).

![Tutorial_01](https://github.com/user-attachments/assets/f348ccf2-5a3f-43d4-b6b7-f77180be675f)

* Download the latest 'scoops.LethalPhonesCustomizationExample.unitypackage' from [releases](https://github.com/CassCoffey/LethalPhones/releases).
* In your new Unity project, click on Assets -> Import Package -> Custom Package.

![Tutorial_02](https://github.com/user-attachments/assets/59022577-a6cd-49c9-9b8d-78fdc4a5d547)

* Navigate to where you downloaded "scoops.LethalPhonesCustomizationExample.unitypackage" and select it.
* Ensure that all of the assets are checked off, and click 'Import'.

![Tutorial_03](https://github.com/user-attachments/assets/3390077c-54d6-4086-a808-b3bb261208f7)

* A number of new folders will be added to your project. Open the new 'CustomizationExample' scene.

![Tutorial_04](https://github.com/user-attachments/assets/dd7830b5-dfbc-440c-be6d-89fd5840aae1)

* You will need Git installed if you don't have it already, follow the guide [here](https://github.com/git-guides/install-git).
* You will also need the Unity Asset Bundle Browser. Click on Window -> Package Manager.
* Press the '+' button on the top left of the Package Manager and select "Add package from git URL…".
* Enter `https://github.com/Unity-Technologies/AssetBundles-Browser.git` as the url and let it download.
* You may need to close and re-open your Unity project if the AssetBundle Browser does not show up under Window.
* You are now ready to make a Skin, Charm, or Ringtone

![Tutorial_05](https://github.com/user-attachments/assets/eb64d87b-6526-4d09-900f-536158138c73)


# Making a Skin
* Download the latest 'LethalPhonesTexturingResources.zip' from [releases](https://github.com/CassCoffey/LethalPhones/releases) if you want a style guide and some texture examples/layouts!
* For LethalPhones, a Skin is a prefab of the phone with your own custom materials applied. In the 'CustomizationExample' scene there is a phone prefab called "Example_Skin" that you can use for creating your own.
* First, right click 'Example_Skin' in the hierarchy and unpack it by going to Prefab -> Unpack Completely.
* Now you are free to change any materials on the Phone object. The Materials folder has the base materials that you can change, but you can also replace them with your own if needed. Phone skins can use any natively available Unity Shaders, and any textures that you add to the project.
* Each of the four phone parts can have their materials changed; the base phone object and its children PhoneAntenna, PhoneDial, and PhoneTop.
* Once you are done customizing the materials on the 'Example_Skin' object, rename it. Skin names must contain "_Skin" at the end, so if I wanted to make a Hazard skin I would call it "Hazard_Skin".
* Drag your customized phone from the scene Hierarchy into the 'Customizations' folder to make a prefab based on it.

# Making a Charm
* For LethalPhones, a charm is a GameObject that is loaded into a Phone's 'CharmAttach' point. In the 'CustomizationExample' scene there is a phone called 'CharmHolder' that you can use for creating your own.
* In the children of 'CharmHolder' there is a 'CharmAttach' empty, this is where you will be adding your GameObject. There is already a 'Example_Charm' prefab there to show you an example. You can edit that or delete it.
* After positioning your charm properly within 'CharmAttach', rename your charm. Charm names must contain "_Charm" at the end, so if I wanted to make a HoardingBug charm, I would call it "HoardingBug_Charm".
* Drag your custom Charm into the 'Customizations' folder to make a prefab based on it.

# Making a Ringtone
* For LethalPhones, a ringtone is any 15 second long .wav or .mp3.
* Ringtones must have "_Ringtone" at the end of their name, so if I wanted to make a ClassicPhone ringtone, I would call it "ClassicPhone_Ringtone".
* Drag your ringtone .wav/.mp3 file directly into the 'Customizations' folder.

# Exporting your Customizations
* If you've followed one or more of the above instructions, you should have placed your own custom Skins/Charms/Ringtones into the 'Customizations' folder.
* There should already be 'Example_Skin', 'Example_Charm', and 'Example_Ringtone' in the 'Customizations' folder, delete these now.
* Click on Window -> AssetBundle Browser to open the AssetBundles window. Then select all of the customizations you want to export from the 'Customizations' folder and drag them onto the AssetBundles window. If you're exporting multiple objects, select 'Create 1 Bundle'.
* Any number of Skins/Charms/Ringtones can be bundled together if you want.
* Name your bundle something unique, like '[username]customphones'.
* Go to the 'Build' tab and click the Build button.
* Wait for the build to finish, then open the root folder of your project. Inside the AssetBundles/StandaloneWindows folder should be your bundle file.

![image](https://github.com/user-attachments/assets/74d21dbe-d7c9-4de8-9d57-0233b58ca63c)

* Rename the file and add ".phoneCustom" to the end.

![image](https://github.com/user-attachments/assets/8c3a8e56-5115-40d0-937f-8e5bc84fb15a)

* This file can now be used in a BepinEx plugin. To use it locally, create a new folder in your BepInEx/plugins folder and place the new ".phoneCustom" file inside.
* For uploading to Thunderstore, follow the [Package Format Documentation](https://thunderstore.io/c/lethal-company/create/docs/). Thunderstore requires you to additionally have a README, icon, and manifest.

![image](https://github.com/user-attachments/assets/26da8136-60a3-4548-8049-f38cccb1b147)
