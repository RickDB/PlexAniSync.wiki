Below steps shows you how to setup [Tautulli](https://tautulli.com/) to push AniList watch updates instantly upon completing of an episode.

## Step 1

Navigate to Tautulli `settings -> Notification Agents` and click on the `+` sign to start adding a new notification agent:

![Step 0](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_0.JPG)

## Step 2

Set your script folder to the PlexAniSync project directory and select `TautulliSyncHelper.py` as the script file.

Only if you want to use headless Python under Microsoft Windows systems copy `TautulliSyncHelper.py` to `TautulliSyncHelper.pyw` and use `TautulliSyncHelper.pyw` as the script file instead.

![Step 1](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_1.JPG)

## Step 3

Tick the `Playback Stop` box

![Step 2](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_2.JPG)

## Step 4

Set your Library name if you have multiple and only want to trigger on Anime, afterwards set the percentage watched to trigger on.

![Step 3](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_3.JPG)

## Step 5

Set the argument for `Playback Stop` to `"{show_name}"` (with single or double quotes depending on OS)

![Step 4](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_4.JPG)

## Step 6

Click on `Show Advanced` in Tautulli and navigate to `Notifications & Newsletters`, tick the `Allow Playback Stop Notifications Exceeding Watched Percent` checkbox

![Step 5](https://github.com/RickDB/PlexAniSync/blob/master/Examples/Tautulli%20Sync/Tautulli_sync_Step_5.JPG)

Without this it will not fire the playback stopped and watched event correctly, see reddit for more info on this:

https://www.reddit.com/r/Tautulli/comments/aqs12y/tautulli_notification_agent_stream_stoppedended/

## Step 7

Enjoy!