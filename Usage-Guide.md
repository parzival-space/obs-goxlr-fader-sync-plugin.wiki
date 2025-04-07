## Intro
The Plugin adds a filter for sound sources in OBS Studio. 
While this filter doesn't directly modulate sound, it allows users to define parameters such as the GoXLR serial number and channel name, determining which GoXLR and channel the plugin syncs to.

![image](https://github.com/parzival-space/obs-goxlr-fader-sync-plugin/assets/38286424/406cb43e-a9e4-4067-8510-ac980b73eecb)


## Selecting an Audio Source for Synchronization
To activate the synchronization for a audio source, follow these steps:

1. <b>Access Filter Settings:</b> Locate the sound source in OBS Studio that you want to synchronize with your GoXLR. Right-click on the source and select "Filters" from the context menu.
2. <b>Add Filter:</b> In the Filters window, click the "+" button to add a new filter.
3. <b>Select the Fader Sync Filter:</b> From the list of available filters, choose the "Sync volume with GoXLR Channel" filter.


## Configuring the Plugin
The plugin requires configuration of two options for each audio source to be synchronized: the "Channel Name" and the "Device Serial".

* <b>Device Serial:</b> This parameter allows you to specify the GoXLR device you want to synchronize with. You can find your device serial in the GoXLR Utility.

* <b>Channel Name:</b> The channel name of the GoXLR channel you want to synchronize with.

![image](https://github.com/user-attachments/assets/f545cf47-eec5-4465-96c3-f5aa2f0e62e2)
