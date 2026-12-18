# Splunk app for Emby

Analyse the logs of your Emby media server in Splunk: logins, playback, library scans and subtitle downloads.

The app is also on Splunkbase: https://splunkbase.splunk.com/app/6874

## What's included

- Field extractions, event types and tags for Emby server events: successful, failed and denied logins, restarts, startup, shutdown and client sync
- Dashboards: Emby play activities, Emby user activities, Scanning activity and Subtitles operations
- An alert for failed authentication that posts to Slack. It uses the Slack alert integration, so install that add-on or change the alert action.

## Data input

The app monitors the Emby server logs on Windows:

```
C:\Users\*\AppData\Roaming\Emby-Server\programdata\logs\embyserver*.txt
```

The events go to the `emby` index with sourcetype `emby_server`. The index is defined in `local/indexes.conf`. If Emby runs on another platform, change the path in `local/inputs.conf`.

## Screenshots

![Emby play activities](metadata/Emby%20play%20activies.png)

![Emby user activities](metadata/Emby%20user%20activities.png)

![Scanning activity](metadata/Scanning%20activity.png)

![Subtitles operations](metadata/Subtitles%20operations.png)

## License

Apache 2.0, see [LICENSE](LICENSE).
