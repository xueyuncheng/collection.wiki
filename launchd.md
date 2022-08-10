
 ~/Library/LaunchAgents/local.download.plist

```xml 
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>local.download</string>
        <key>Program</key>
        <string>/path/to/script.sh</string>
        <!-- <key>RunAtLoad</key>
		<true/> -->
        <key>StartCalendarInterval</key>
        <dict>
            <key>Month</key>
            <integer>8</integer>
            <key>Day</key>
            <integer>10</integer>
            <key>Hour</key>
            <integer>2</integer>
            <key>Minute</key>
            <integer>30</integer>

            <key>StandardInPath</key>
            <string>/tmp/test.stdin</string>
            <key>StandardOutPath</key>
            <string>/tmp/test.stdout</string>
            <key>StandardErrorPath</key>
            <string>/tmp/test.stderr</string>
        </dict>
    </dict>
</plist>
```


```sh
plutil <path>
launchctl start <label>
launchctl stop <label>
launchctl load -w <path>
launchctl unload -w <path>
launchctl list
```