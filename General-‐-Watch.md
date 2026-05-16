With everything setup, you are free to watch these stations in any downstream consumption program like Channels DVR, VLC, and others. The capture tools provide the necessary playlist link with all the stations to do that integration:

![image](https://github.com/user-attachments/assets/e704dd06-540e-498e-a73b-6a4f1c489172)

![image](https://github.com/user-attachments/assets/35e70760-9ff8-42db-b3f1-5bd71ac67a77)
![image](https://github.com/user-attachments/assets/e43a9141-6e8c-49cb-a4c7-7109534494da)

You can also get sub-lists with app-specific stations using the ADBTuner "provider" or Roku Bridge "playlist". Just remember that, no matter the tool, the playlist must have a MPEG-TS stream format assigned to it.

![image](https://github.com/user-attachments/assets/113ebf54-b6b5-4174-9530-2419e1d46222)

While it's certainly possible to do this integration directly into providers like [Channels DVR](https://getchannels.com/docs/channels-dvr-server/how-to/custom-channels), it is highly encouraged to use **[Playlist Manger](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki/Extensions-%E2%80%90-Playlist-Manager-%5BPLM%5D)** (a **[Streaming Library Manger](https://github.com/babsonnexus/stream-link-manager-for-channels/wiki)** extension). This is because you can stack the same station from various different source playlists (“children”) and only end up with one relevant “parent” copy to play, based on a user-defined priority. That way, if one source goes away or fails, the next will seamlessly slide into place.

![image](https://github.com/user-attachments/assets/d3fdd978-fe1b-40cb-bbaf-4a7598d4a7e4)

Many of these stations are currently available through TVE or FAST providers, and therefore do not need this solution. Nonetheless, that might not be the case any day now, so it pays to have backups already in place and ready to go in such an eventuality. Further, **Playlist Manager** has other useful features, such as renumbering stations, replacing logos, and much more!