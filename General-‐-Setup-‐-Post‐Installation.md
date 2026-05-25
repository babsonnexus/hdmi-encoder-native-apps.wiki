With installation complete and everything in place, there are several required and optional steps to take.

1. **REQUIRED:** Update local stations (NBC, CBS, FOX, PBS)

    Unless you live in the same market as the default station list, you will want to update for your locale. This is as simple as editing the station, changing its name, and updating its Gracenote ID so it can get correct guide data.

    ![image](https://github.com/user-attachments/assets/cd9928c7-d382-4957-85e0-4222fe616e67)

    ![image](https://github.com/user-attachments/assets/220115fb-0640-425c-a192-cd5e391f1284)

    In order to get the Gracenote ID, follow the directions [here](https://community.getchannels.com/t/gracenote-guide/45587/6).

    You should also change the secondary station(s) on your PBS lineup to match what you have, as well as add other stations, if available. See directions [here](https://github.com/babsonnexus/hdmi_encoder_native_apps/wiki/General-%E2%80%90-Stations-%E2%80%90-Adding-New).

2. **OPTIONAL:** Modify the station numbers

    The default station numbers are organized by providers, not purpose or any other logic. If you would like to change them, you are more than free to do so. There are other tools that can change the station numbers for you, too, as highlighted [here](https://github.com/babsonnexus/hdmi_encoder_native_apps/wiki/General-%E2%80%90-Watch).

    Just know that within ADBTuner, that you can also modify the display order through the `Sort Order` field. Roku Bridge does not currently have something like that, so you have to do the ordering from within its configuration file itself.

3. **OPTIONAL:** Delete stations you don’t want

    You do not have to keep the stations you do not want, but there is no harm in maintaining them in the program and then hiding them in downstream station management tools. Given that, it is recommended to preserve all of them.

4. **REQUIRED:** Test every station

    In ADBTuner, clicking the `Preview` button with each station will allow you to watch the configurations work in action, and thus confirm everything is happening as expected. In Roku Bridge, you can use the `Live TV Preview` area to similar effect. If everything is successful there, then it will also be so in all downstream apps like Channels DVR.

    Note that if you are using FireTV for your dongle, some apps may be a different version. Should that be the case, you will need to edit the station and select the correct app name.

    ![image](https://github.com/user-attachments/assets/1fcc0cff-3b38-40a6-8f94-d149a99e45b6)

    That said. some apps have included an "alternative" app to try for just such a situation, so this action may not be necessary for you:

    ![image](https://github.com/user-attachments/assets/3f71fd7a-93ec-476b-89df-2e9562b46330)

5. **OPTIONAL:** Adjust step times

    _**NOTE:** This requires a loaded configuration/plugin or a cloning approach, not an imported/sync'ing one to do._

    Within the configurations/plugins, all of the various steps are shown, such as move up, down, left, right, hitting center, and others. Although these commands can be put in back-to-back, that is how a machine with no restraints would act. These apps expect a person with human reaction speeds. As such, various waits have been put in between steps to allow for this, as well as make sure certain screens load.

    ![image](https://github.com/user-attachments/assets/bcfce04d-35d0-4ede-a4a3-6491ec4644c4)

    ![image](https://github.com/user-attachments/assets/beed616a-bf56-45a7-88eb-df36913d94be)

    These waits are controlled by the “sleep” (ADBTuner) or "wait" (Roku Bridge) commands, with the value next to it being the number of seconds to hold on. The default values are conservative, which means they may be taking longer than necessary for safety reasons. You are free to adjust these sleep/wait times if you believe it will help speed up or slow down the process as necessary. Please see the warning [here](https://github.com/babsonnexus/hdmi_encoder_native_apps/wiki/General-%E2%80%90-Stations-%E2%80%90-Adding-New) about this, though, before proceeding.

6. **OPTIONAL:** Turn off displaying loading and navigating

    _**NOTE:** This requires a loaded configuration/plugin or a cloning approach, not an imported/sync'ing one to do._

    As shown in the GIF on the main page, by default, the loading of the app and the navigation steps to starting the stream are shown. This is recommended to stay that way because many of these stations will take a long time to load, including up to around 50 seconds or even more. Some users and programs may interpret a spinning blankness to be an error and try to launch again, which would negate the sequence. However, if you are confident that is not an issue, you can turn this off.

    **ADBTuner**

    ![image](https://github.com/user-attachments/assets/c6213100-073a-4abd-a224-b9417b70b83d)

    The global settings shown here in the configuration can be changed to the following, then then they will no longer show the loading and navigation process.

    ```
    "use_fixed_delay": false,
    "fixed_delay_seconds": 0,
    ```

    **Roku Bridge**

    For each station, you can add a `Blanking Duration` to transmit a black screen while the actions still happen.

    ![image](https://github.com/user-attachments/assets/c1ae7ed6-3489-47c8-8ad6-d8d323113f63)
