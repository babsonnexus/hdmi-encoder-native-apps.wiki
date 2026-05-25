After **ABDTuner** and/or **Roku Bridge** is/are in place and properly set up, there are only two items needed: the configurations/plugins and the stations.

* “Configurations” are how ADBTuner knows how to act, as are "Plug Ins" in Roku Bridge. They consist of simple files that contain coded instructions. Out of the box, ADBTuner and Roku Bridge have default approaches that work great with the deep linking method, but that is not what is needed here. Instead, a set of customized configurations/plugins have been made available for you.

* The “stations” are the list of actual channels that you want to be able to launch. Each one is tied to a specific configuration/plugin, hence why that step is important to complete first. Similar to configurations/plugins, stations are also just a simple file with all the pertinent details.

With both of these available in the proper locations and loaded, you will have access to everything shown in this repository, or whatever slice you might desire. There are two ways to approach this: using **OliveTin for Channels** or tool built-in importing. No matter the approach, you should end up with all or a subset of the stations.

   ![image](https://github.com/user-attachments/assets/789c86c9-43b2-4982-9a67-98e4ed7dde33)

   ![image](https://github.com/user-attachments/assets/f7faac3c-203e-4379-9fd5-821af855ac81)

#### OPTION 1: OliveTin for Channels

Under `Project One-Click` are selections for deploying the configurations and stations. For Android TV/ADBTuner, there is this one:

![image](https://github.com/user-attachments/assets/5e927b81-2805-44da-9783-94d8a39cf4fa)

And for Roku/Roku Bridge, this one is available:

_[COMING SOON]_

With these, you can either deploy to an existing ADBTuner/Roku Bridge installation, or use it to create a new new one. Either way, you select which app-associated stations you want from a dropdown list.

![image](https://github.com/user-attachments/assets/fa81d042-a427-4432-9bd0-34467ec98d4f)

It is recommended to deploy "ALL" to get everything, but you can choose individual providers per app. You can also at first deploy everything and then use the `NATIVE_REMOVE` function to delete an app and the stations associated with them.

![image](https://github.com/user-attachments/assets/89384dc3-d3a5-40f8-9054-fdcae7b5e4c5)

This deployment method also automatically links all the configuration/plugins, as described below, whether you are using a specific one or not.

#### OPTION 2: Built-in Import

1. **Configurations/Plugins**

    **ADBTuner**

    On the `Configurations` page in the ADBTuner webpage, there is a section for importing these from a repository.

    ![image](https://github.com/user-attachments/assets/fe2ded06-5026-45c9-82d0-b3cfbc5a6677)

    Put `https://github.com/babsonnexus/hdmi_encoder_native_apps` in there and click `Import`. After that, you should end up with something like this:

    ![image](https://github.com/user-attachments/assets/a2c872b3-eb02-4ed1-86f7-8b0089071f4d)

    Note the `Auto-update repositories every` setting. This means that as Configurations are modified and/or added to this repository, they will be automatically downloaded and loaded into your Container.

    **Roku Bridge**

    Roku Bridge offers a simple way to get all the plugins under the `Plugin Management` area.

    ![image](https://github.com/user-attachments/assets/37b63818-9917-4a8e-8907-5faf8a5a311a)

    Here, you can just click `Sync Plugins from Repo` and they will automatically be added to the program. Otherwise, you can manually import the plugins. Navigate to the [plugins files repository](https://github.com/babsonnexus/hdmi-encoder-native-apps/tree/main/roku_bridge_native/plugins), select the one or ones you want (dependent upon which app collection you desire), and then click the button to download the raw file:

    ![image](https://github.com/user-attachments/assets/49a843e6-3819-4a3a-9513-a8c6768d269f)

    After that, within Roku Bridge's interface, upload each plugin one at a time with the `Upload Plugin` button as shown above.

2. **Stations**

    Navigate to the stations files repository (**[ADBTuner](https://github.com/babsonnexus/hdmi_encoder_native_apps/tree/main/adbtuner_native/stations)** | **[Roku Bridge](https://github.com/babsonnexus/hdmi_encoder_native_apps/tree/main/roku_bridge_native/stations)**), select the one or ones you want (dependent upon which app collection you desire), and then click the button to download the raw file:

    ![image](https://github.com/user-attachments/assets/49a843e6-3819-4a3a-9513-a8c6768d269f)

    Once you have the ones you want, you'll need to get them into the appropriate program. Successfully importing will result in the stations as shown above.

    **ADBTuner**

    Open the main webpage, navigate down to “Channels” and click the “Import / Export” link.

    ![image](https://github.com/user-attachments/assets/6d3a8f16-8bad-4c9e-b201-e39a063d11d4)

    This will bring up a menu where you can select the file and import what was downloaded.

    ![image](https://github.com/user-attachments/assets/4adec1e8-f91f-4b3a-8868-5585b5dfa274)

    **Roku Bridge**

    _[REQUESTED DEVELOPMENT]_

    You can also just add the stations to your existing setup using the Backup & Restore method.

    ![image](https://github.com/user-attachments/assets/b240000b-e46c-4b5b-97f1-518e26335110)

    Do a backup and you will get the configuration JSON file. Modify this, and you will be able to copy and paste the contents of the station file(s) into this one.

    ![image](https://github.com/user-attachments/assets/9c8ad0d9-bcdc-4132-80d6-59300e9f4878)

    After doing so and saving, upload to replace your existing configuration. _**NOTE:** This is also a method you can you to change the station display order or do any other types of mass edits, if so desired._