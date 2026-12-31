# Lucarne: a recording the user started goes on in the background

This recording shows why Lucarne uses `FOREGROUND_SERVICE_DATA_SYNC`.

1. The user watches a channel and starts a recording.
2. The user leaves Lucarne. The recording goes on, and a notification says so.
3. The user comes back to Lucarne and stops the recording. It is in the list of recordings, longer than when the user left.

The service runs only while a recording started or scheduled by the user is in progress, or while a television chosen by the user plays a video through this device. If it stopped, the recording would be cut, or the television would stop playing.

Lucarne provides no channels. The channel in this recording is a clip made for Lucarne.

![A recording going on in the background](enregistrement-arriere-plan.gif)

[The same video (MP4)](https://raw.githubusercontent.com/cybermorphfr/Lucarne-versions/main/essai/enregistrement-arriere-plan.mp4)
