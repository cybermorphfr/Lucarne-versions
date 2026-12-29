# Lucarne: a download the user started goes on in the background

This recording shows why Lucarne uses `FOREGROUND_SERVICE_DATA_SYNC`.

1. The user taps **Télécharger** (Download) on the page of a film.
2. The user leaves Lucarne. The download goes on, and a notification says **Téléchargement en cours** (Download in progress).
3. The user comes back to Lucarne: the download went from 11 % to 71 % in the meantime, then it ends (**Téléchargé**).

The service only runs while a download or a recording started by the user is in progress.

![Recording of a download going on in the background](telechargement-arriere-plan.gif)

[The same recording as a video (MP4, 49 seconds)](https://raw.githubusercontent.com/cybermorphfr/Lucarne-versions/main/essai/telechargement-arriere-plan.mp4)
