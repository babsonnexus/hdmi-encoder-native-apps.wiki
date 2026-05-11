In order to add a new station, we need to understand if it's within an existing app, or a new one. In the latter situation, it will also depend upon what steps are required to get to the live content and start playing.

### ADBTuner

Let's look at a situation like with the PBS subnets. Each of the apps has a configuration already set up with its steps, and this is what is assigned to those stations.

![image](https://github.com/user-attachments/assets/d9657bfe-4d0a-4df5-88dc-1c95620f6841)

The critical difference between these stations is an area for a certain repeating looping step, like pressing down. This can be seen in the code:

![image](https://github.com/user-attachments/assets/f7af1ed1-96ed-4a3d-9cf5-03f03f1fdaaa)

In the case of PBS, all we need for a new station is the same configuration, but witht he `URL or Identifier` field set to the number of times we want to go through the loop.

![image](https://github.com/user-attachments/assets/e2beb4e5-89fc-42dd-b615-bd2c65f16ddd)

Thus, for another subnet, the value would be `2` and the same configuration would be selected. This is also true among many other cases where the existing configurations can be used, even if they have extra steps. For instance, **AMC** uses the same configuration and settings as **A&E** even though technically the first step of pressing `Up` is unnecessary. More aptly, a different app from the same provider will usually also have the same navigation layout, and therefore existing configurations can be used. As an example, **A&E Global Media** apps A&E, History, and FYI all use the same configuration, but Lifetime has a different set due to its layout.

Like Lifetime, in some situations (such as a net new provider and app) a new configuration is needed for differing steps or additions to existing ones. To begin, it is necessary to track each one of the button presses to get to the live content, which in turn will yield what should be in a configuration. If it is similar to an existing one with just some slight changes, you could even just click `Clone` to get a copy of all its contents as a starting point.

![image](https://github.com/user-attachments/assets/5a0bd7eb-befd-4f3e-9543-5ef22665f479)
![image](https://github.com/user-attachments/assets/55eb1e4c-4a33-40cf-9ba4-598573457d89)

Most critical to this process is the the `uuid`. This is a randomly generated unique identifier, so we want to make sure we always have one that differs completely from the others. This is how ADBTuner knows that there are individual and differing configurations available. By doing the clone action, you technically don't have to worry about this because it automatically assigns a new `uuid`. However, for the purposes of this project and sharing, the preferred naming structure is `0AppPlay-####-0000-0000-APP000000000` where `####` is the station group numbering and `APP` is the app name, taking over extra zeros as needed. After that, no matter what you are looking to do, the steps are the same. Start off by modifying the `name` row so that it contains a value to represent the button presses that need to happen. This is how we ended up this things like:

```
"name": "App Play - PBS",
```

Then it is just a matter of what button presses you need to happen. These are generally `KEYCODE_DPAD_xxxx` functions like `UP`, `DOWN`, `LEFT`, `RIGHT`, and `CENTER`, but there is a possibility of other presses that could be useful. A complete list can be found [here](https://developer.android.com/reference/android/view/KeyEvent.html). Further, as noted before, you can (and should) also use loops, which is what would be useful here for repetitive motions:

```
        {
            "ADB_LOOP": {
                "iterations": 2,
                "commands": [
                    "input keyevent KEYCODE_DPAD_DOWN",
                    "sleep 2"
                ]
            }
        },
```

Note the `sleep` shown, which is the pause between button presses. Some apps may require more or less time depending upon how responsive they are. Generally, we want to be more careful than what is necessary.

_**WARNING:** The total time, including app startup, must be less than 60 seconds. If it takes more time, ADBTuner assumes the process failed and releases the tuner. Make sure your total process time stays well below this threshold to be safe, leaving plenty of contingency in case there are any hiccups._

In the end, though, we’ll end up with a new configuration that looks like this:

```
{
    "name": "App Play - PBS",
    "author": "babsonnexus",
    "version": "2026.05.10.1534",
    "description": "Force stops an app, opens that app, and then moves in a specific pattern to get to an item to play. Use the 'URL or Identifier' field for the number of loops to run in the station selection step(s).",
    "uuid": "0AppPlay-1400-0000-0000-PBS000000000",
    "global_options": {
        "wait_for_video_playback_detection": false,
        "use_fixed_delay": true,
        "fixed_delay_seconds": 1,
        "check_for_and_clear_whos_watching_prompts": false,
        "wait_after_post_playback_start_commands_seconds": 0
    },
    "pre_tune_commands": [
        "input keyevent KEYCODE_MEDIA_STOP",
        "am force-stop '||TARGET_PACKAGE_NAME||'"
    ],
    "tune_commands": [
        "adbtuner_open_app '||TARGET_PACKAGE_NAME||'",
        "sleep 10",
        "input keyevent KEYCODE_DPAD_LEFT",
        "sleep 2",
        "input keyevent KEYCODE_DPAD_DOWN",
        "sleep 2",
        "input keyevent KEYCODE_DPAD_CENTER",
        "sleep 5",
        "input keyevent KEYCODE_DPAD_LEFT",
        "sleep 2",
        {
            "ADB_LOOP": {
                "iterations": "||TARGET_URL_OR_IDENTIFIER||",
                "commands": [
                    "input keyevent KEYCODE_DPAD_DOWN",
                    "sleep 2"
                ]
            }
        },
        "input keyevent KEYCODE_DPAD_CENTER"
    ],
    "post_playback_start_commands": [],
    "post_tune_commands": [
        "input keyevent KEYCODE_MEDIA_STOP",
        "input keyevent KEYCODE_MEDIA_PAUSE",
        "input keyevent KEYCODE_HOME",
        "am force-stop '||TARGET_PACKAGE_NAME||'"
    ]
}
```

Save the configuration, and then it will be available to select with the new station you make.

![image](https://github.com/user-attachments/assets/517cb0b2-620b-4fcb-a775-c368758f1d88)

Please note that even though these configurations are in alphabetical order, it can be a bit tricky finding the one you want if there are a lot of them. It is recommended to use the search field to narrow this down.

![image](https://github.com/user-attachments/assets/eb35beb9-ef6a-4dd7-8a47-eb39f6a584a0)

Otherwise, you can go about filling in the fields for the stations you are creating. Of key importance, when creating the station, be sure to put some textual value in the `URL or Identifier` field. It doesn’t matter much, just something like `http://thing.com` will do.

![image](https://github.com/user-attachments/assets/eb2b95e7-7a1c-4c13-8e20-9074c89d467d)

Then, once you add the station, edit it again to change the `URL or Identifier` to a number, that value being the number of times to go through the loop, if you are following the process as shown above. After that, all you need to do is click `Preview` and confirm it is working as expected, making any adjustments to the configuration as necessary. Otherwise, it will be available in whatever tool you use the next time you update the m3u playlist.

### Roku Bridge

_[COMING SOON]_