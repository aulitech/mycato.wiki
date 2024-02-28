# MacOS Issue
In macOs versions 14.0x-14.3x there is an issue preventing proper operation of mycato. Apple has incorporated a fix in 14.4, scheduled for release in late March, 2024. 

To use mycato on a Mac running 14.0x-14.3x the attached system file must be installed by someone with admin privilege for the machine. After installation mycato is usable without further intervention. The source code is annotated below for security audit.

## Installation

1. Download the file below by clicking on it. By default, the file should be placed in your "Downloads" folder

   [tech.auli.cato.plist.txt](https://github.com/aulitech/mycato/files/14320544/tech.auli.cato.plist.txt) 

1. Open the "Terminal" application. It can be found using Launchpad (under Utilities), Spotlight (search for "term"), Siri (Hey Siri, open Terminal, or in Applications->Utilities.

1. Cut/paste the following line into the terminal window and press enter. This will rename and copy the file into a protected system folder. You will be prompted for an admin password which must be typed correctly. Press enter.
    ```
    sudo cp ./Downloads/tech.auli.cato.plist.txt /Library/LaunchDaemons/tech.auli.cato.plist```
1. Cut/paste again. This line activates the fix permanently.
   ```
   sudo launchctl load -w /Library/LaunchDaemons/tech.auli.cato.plist```
## Verification

To verify correct installation, cut/paste again, then connect/disconnect/connect Cato from USB, waiting about 10 seconds between steps.

```
log stream --predicate 'process == "logger"
```

You should see output similar to:

```
logger: Checking AULI_CATO: /dev/disk4s1 on /Volumes/AULI_CATO (msdos, local, nodev, nosuid, noowners, noatime)
logger: Unmounting AULI_CATO to change mount options.
logger: Mounting AULI_CATO to prevent data loss.
```

## Removal

If it becomes necessary to remove this fix, open terminal and cut/paste:
```
   sudo launchctl unload -w /Library/LaunchDaemons/tech.auli.cato.plist
   sudo rm /Library/LaunchDaemons/tech.auli.cato.plist
```

## Source Code and Explanation

MacOS has a built-in capability ("launchd") to look for system events, including USB connections, and invoke actions when they occur. launchd is configured using "property lists", human-readable files written in XML.

This workaround is a .plist which watches for changes to /Volumes, a special folder Mac uses as the mounting point for all storage including disks, SSD and USB. When a change is detected within /Volumes, a script file embedded within the .plist is launched. 

The script creates a list of all connected devices with AULI_CATO in the name. It checks to see if the device is mounted "read-only", used by Cato for gesture collection, or "synchronous", the correct operating mode. In either case, the script does nothing with the device.

If an AULI_CATO volume is found that is neither read-only nor synchronous that volume is unmounted. Up to 3 attempts are made to mount the device synchronous.

The system log facility, logger, is used to report key activities which can be observed as described in "Verification" above

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>tech.auli.cato</string>
        <key>ProgramArguments</key>
        <array>
            <string>/bin/sh</string>
            <string>-c</string>
            <string>
                mounts=`mount | grep "$NAME"`
                [[ -z $mounts ]] &amp;&amp; logger "$NAME is not mounted." &amp;&amp; exit 1
                while IFS= read -r line  || [[ -n "$line" ]]
                do
                    logger "Checking $NAME: $line"
                    disk=""
                    [[ $line =~ (/dev/[[:alnum:]]+) ]] &amp;&amp; disk=${BASH_REMATCH[1]}
                    [[ -z $disk ]] &amp;&amp; logger "No /dev entry for $NAME." &amp;&amp; continue
                    [[ $line =~ synchronous ]] &amp;&amp; logger "$NAME is safely connected." &amp;&amp; continue
                    [[ $line =~ read-only ]] &amp;&amp; logger "$NAME is read-only." &amp;&amp; continue
                    logger "Unmounting $NAME to change mount options."
                    /usr/sbin/diskutil unmount $disk &gt;/dev/null 2&gt;&amp;1
                    count=0
                    logger "Mounting $NAME to prevent data loss."
                    while [[ ! `/usr/sbin/diskutil mount -mountOptions sync,noasync,nodev,nosuid,noowners "$disk"` ]]
                    do
                        logger "Can't mount $NAME. Retrying in 1 second."
                        sleep 1
                        count=$((count+1))
                        [[ $count -gt 3 ]] &amp;&amp; logger "Gave up." &amp;&amp; break
                    done
                done &lt;&lt;&lt; "$mounts"
            </string>
        </array>
        <key>EnvironmentVariables</key>
        <dict>
            <key>NAME</key>
            <string>AULI_CATO</string>
        </dict>
        <key>WatchPaths</key>
        <array>
            <string>/Volumes</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
    </dict>
</plist>