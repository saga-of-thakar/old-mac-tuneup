# Old Mac tune-up

A step-by-step guide to making an older Mac usable again by stripping out what it doesn't need. It was written while reviving a 2015 MacBook Air (Intel i5, 4 GB of soldered RAM, macOS Sonoma via OpenCore Legacy Patcher), and it applies to any Intel Mac from about 2012 to 2017.

You can follow it by hand, or open Terminal on the Mac and point Claude Code at this file ("follow README.md, one step at a time, ask before each change").

**Time:** about an hour. **You need:** the admin password, and the charger plugged in.

**Ground rules**
- **Diagnose first.** "It's slow" can mean very different things. On the first Mac, the worst slowdown came from an empty battery, not from software.
- **One change at a time.** Note what you changed (a text file is enough), so you can undo it.
- **Don't delete system files or built-in apps.** Unused apps cost disk space, not speed.

---

## Step 0 - Know the machine

```sh
sysctl -n hw.model machdep.cpu.brand_string
echo "RAM: $(( $(sysctl -n hw.memsize) / 1073741824 )) GB"
sw_vers -productVersion
df -h / | tail -1
ls /Library/LaunchDaemons /Library/LaunchAgents | grep -i dortania   # any output = OpenCore Legacy Patcher is installed
```

- **4 GB or less:** memory is the bottleneck. Steps 3 and 7 matter most.
- **Under about 15% disk free:** free up space first. macOS needs room for swap.
- **OpenCore Legacy Patcher (OCLP) installed:** see the [OCLP notes](#oclp-notes) before you change any updates.

## Step 1 - Check why it's slow right now

```sh
uptime                                  # load averages; on a 2-core i5, above ~4 means it is overloaded
pmset -g therm                          # CPU_Speed_Limit below 100 = the CPU is being held back
pmset -g batt                           # battery %
memory_pressure | tail -1               # free memory %
sysctl vm.swapusage
ps -Aceo pcpu,rss,comm -r | head -15    # top CPU users (rss is memory in KB)
```

What the numbers mean:

| You see | Meaning | Do this |
|---|---|---|
| `CPU_Speed_Limit` below 100 and the battery near 0% | The Mac caps the CPU when the battery is almost empty, even on the charger | Charge to about 15% and the cap lifts. Don't let it drain to zero (Step 8) |
| `CPU_Speed_Limit` below 100 and the battery is fine | Heat | Clean the vents, use it on a hard surface. Look up a fan clean or new thermal paste |
| Very high load in the first 20 minutes after a restart | Spotlight indexing and security scans catching up | Wait. It settles by itself |
| Swap used above 1 GB, free memory below 20% | Too much open | Step 7 |
| One app at a constant 50%+ CPU | That app | Quit it, or find out why |

Also check the battery's health, because a worn battery makes the CPU cap happen more often:

```sh
system_profiler SPPowerDataType | grep -E "Cycle Count|Condition"
```

## Step 2 - Uninstall what can run in the browser

Slack, Discord, Notion, Teams, Spotify, Zoom (for joining calls) and others all work as browser tabs. A desktop app is a whole extra browser engine running in the background.

Keep **one** browser. Two browsers means two copies of everything.

Dragging an app to the Trash leaves its data and background updaters behind. To remove an app fully:

```sh
APP="/Applications/Notion.app"                                      # change this
ID=$(defaults read "$APP/Contents/Info" CFBundleIdentifier); echo "$ID"
osascript -e "quit app id \"$ID\""
# Look at what will be removed BEFORE you remove it:
ls -d ~/Library/{Application\ Support,Caches,Preferences,Saved\ Application\ State,Logs,HTTPStorages,WebKit}/*"${ID}"* \
      ~/Library/Application\ Support/"$(basename "$APP" .app)" 2>/dev/null
ls ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons | grep -i "$(echo $ID | cut -d. -f2)"
```

Then move the app and those folders to the Trash in Finder. For any LaunchAgent the list showed:

```sh
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/<name>.plist   # then trash the plist
```

Big leftovers are common. On the first Mac, Claude desktop's data was 11 GB, Notion's 1.3 GB and Chrome's profile 1.2 GB.

**Before you trash a browser's profile, export its bookmarks and passwords.**

## Step 3 - Nothing starts at login

- **System Settings > General > Login Items:** remove everything under "Open at Login". Under "Allow in the Background", switch off anything you don't recognise as needed. Leave Apple items and the OCLP items alone.
- Check what's left:

```sh
osascript -e 'tell application "System Events" to get name of every login item'
ls ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons
```

- **System Settings > Desktop & Dock:** switch **on** "Close windows when quitting an application", so that apps don't reopen all their old windows. When you shut down, untick "Reopen windows when logging back in".

## Step 4 - Turn off animations and transparency

Old graphics chips struggle with transparency and motion, and on OCLP Macs this matters a lot.

```sh
defaults write com.apple.universalaccess reduceMotion -bool true
defaults write com.apple.universalaccess reduceTransparency -bool true
defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool false
defaults write NSGlobalDomain NSWindowResizeTime -float 0.001
defaults write com.apple.dock launchanim -bool false
defaults write com.apple.dock expose-animation-duration -float 0.1
defaults write com.apple.dock autohide-time-modifier -float 0.2
defaults write com.apple.dock mineffect -string scale
defaults write com.apple.dock show-recents -bool false
defaults write com.apple.finder DisableAllAnimations -bool true
killall Dock Finder
```

If the two `universalaccess` lines fail with a permissions error, set them in **System Settings > Accessibility > Display** instead.

**Wallpaper:** pick a solid colour (System Settings > Wallpaper > Colors), or from Terminal:

```sh
osascript -e 'tell application "System Events" to tell every desktop to set picture to "/System/Library/Desktop Pictures/Solid Colors/Space Gray.png"'
```

**Undo:** run the same commands with `-bool true` and `false` swapped, or `defaults delete <domain> <key>`, then `killall Dock Finder`.

## Step 5 - Widgets, Siri, Handoff, Screen Time

Do these in System Settings. That's the only way the changes stick.

- **Widgets:** right-click the desktop > Edit Widgets > remove every widget. Click the clock in the menu bar > Edit Widgets > remove every widget there too. Then go to Desktop & Dock > Widgets and switch off "Show widgets" on the desktop.
- **Siri:** Siri & Spotlight > switch Siri off.
- **Spotlight:** Siri & Spotlight > Spotlight > untick the categories you never search. Keep indexing on, because search needs it. To keep a big code or data folder out of the index, rename it to end in `.noindex`.
- **Handoff:** General > AirDrop & Handoff > switch off "Allow Handoff".
- **Screen Time:** switch it off if you don't use it.
- **Notifications:** switch off apps you don't need notifications from.

The first Mac also tried switching widgets off from Terminal (`pluginkit -e ignore`), but macOS switched them back on within the hour. Use the System Settings route.

## Step 6 - Make the browser lighter

The steps below are for **Brave**. Chrome has the same settings under slightly different names.

**In Settings:**
- `brave://settings/performance`: Memory Saver **on**. It's the most useful single setting on 4 GB.
- `brave://settings/system`: "Continue running background apps when Brave is closed" **off**.
- `brave://settings/search`: choose your search engine.
- `brave://settings/privacy`: switch off "Automatically send diagnostic reports".
- `brave://extensions`: remove every extension you don't use daily.

**Switch off Brave's extras for good (optional).** [`brave-policy.plist`](brave-policy.plist) in this repo switches off Leo AI, Rewards, Wallet, VPN, Tor, News, Talk, Playlist, Speedreader, the Wayback prompt, usage reporting and promotions, and switches Memory Saver on. Install it with:

```sh
sudo mkdir -p "/Library/Managed Preferences"
sudo cp brave-policy.plist "/Library/Managed Preferences/com.brave.Browser.plist"
sudo chown root:wheel "/Library/Managed Preferences/com.brave.Browser.plist"
sudo chmod 644 "/Library/Managed Preferences/com.brave.Browser.plist"
sudo killall cfprefsd
```

Restart Brave with `brave://restart`, then check `brave://policy`: every line should say **OK**.

- After this, Brave shows **"Managed by your organization"**. That only means a policy file is installed. No organisation is involved.
- The **search engine and crash-report policies don't work on a personal Mac.** Brave ignores them unless the Mac is enrolled in company management, so set those two in Settings.
- **Undo:** `sudo rm "/Library/Managed Preferences/com.brave.Browser.plist"`, then restart Brave.

**After any browser update, check that it still uses the graphics chip.** Open `brave://gpu` (or `chrome://gpu`). Under "Graphics Feature Status", most lines should say "Hardware accelerated". If they say "Software only", the update has lost the graphics chip and everything will feel slow. On the first Mac, Brave 1.100 (Chromium 158) did exactly this, so it was rolled back to 1.88 and stopped from updating. See the [OCLP notes](#oclp-notes).

## Step 7 - Habits that matter more than any setting

- **Tabs cost memory.** Roughly 100-300 MB each; Gmail and Google Docs use more. Close what you're done with.
- **Cmd+Q, not the red button.** Closing the window often leaves the app running.
- **Restart every few days.**
- **Cmd+Tab** is faster than clicking the Dock.
- **Check Activity Monitor > Memory** when it feels slow. Yellow or red memory pressure means close something.
- **Clear long Terminal sessions** with Cmd+K. A huge scrollback makes Terminal slow.

## Step 8 - Power and sleep

- **Let it sleep.** System Settings > Lock Screen / Battery, or from Terminal:

```sh
sudo pmset -a disablesleep 0
sudo pmset -c sleep 15 displaysleep 5      # on the charger
sudo pmset -b sleep 10 displaysleep 2      # on battery
pmset -g                                    # check; also lists apps that are keeping it awake
```

- **Don't run the battery flat.** As Step 1 shows, an empty battery caps the CPU until it recharges.
- If the Mac must stay awake for a long task, run that task with `caffeinate -i <command>` rather than switching sleep off for good.

## Step 9 - Updates: a deliberate trade-off

- **Keep security updates on** for a Mac you use for email, banking or work: System Settings > General > Software Update > (i) > "Install Security Responses and system files".
- **Switch off automatic macOS upgrades** (major versions). A new major macOS is heavier, and on an unsupported Mac it can break things. On the same screen, switch off "Download new updates when available" and "Install macOS updates".
- The first Mac had all updates switched off because it's a spare, tinkering machine. **That's not a recommendation for a daily computer.**

## OCLP notes

Only for Macs running a newer macOS through **OpenCore Legacy Patcher**:

- **Don't remove `com.dortania.opencore-legacy-patcher.*`** from `/Library/LaunchAgents` or `/Library/LaunchDaemons`. Those items re-apply the graphics and Wi-Fi patches after updates.
- **Before installing any macOS update,** check that OCLP supports it (see the OCLP GitHub releases), then run OCLP's "Post-Install Root Patch" after the update.
- **Don't delete built-in apps from the system volume** (TV, Music and the rest). There's no speed gain, and it can break the root patches.
- **Graphics:** many older Macs don't fully support Apple's Metal graphics on patched macOS. Browsers that drop their older OpenGL path (Chromium 158+ was one) fall back to software drawing. Check `brave://gpu` after each browser update (Step 6). If it says "Software only":
  1. Reinstall the previous version from the browser's GitHub releases (Brave: github.com/brave/brave-browser/releases). Pick the `.dmg` for the version that worked.
  2. Stop the auto-updater from replacing it: `chflags uchg "/Applications/Brave Browser.app"` (a lock badge then appears on its icon). To stop the "update available" prompt as well, add `0.0.0.0 updates.bravesoftware.com` to `/etc/hosts`.
  3. Test each new release before you unlock: run it from a separate folder with `--user-data-dir=/tmp/test-profile` and check `brave://gpu`.
  4. You won't get browser security fixes while it's pinned. Recheck for a fixed release every few weeks.

## Things that don't help

- **"Cleaner", "RAM booster" and "optimizer" apps.** They add a background process and free nothing that macOS wouldn't free anyway.
- **Deleting built-in apps.** They take disk space, not memory or CPU.
- **Clearing caches by hand.** Apps rebuild them and run slower meanwhile.
- **Adding RAM to a MacBook Air or a Retina MacBook Pro.** It's soldered to the board. Older non-Retina MacBook Pros and iMacs often can be upgraded, so look up the exact model.
- **A faster SSD in a 2015 MacBook Air.** The connection is PCIe 2.0, so a new SSD adds space, not speed.

## Checklist

- [ ] Step 0: model, RAM, macOS and disk noted; OCLP yes or no
- [ ] Step 1: no CPU speed limit, battery healthy, load normal
- [ ] Step 2: browser-able apps uninstalled fully; one browser
- [ ] Step 3: Login Items empty; no unknown LaunchAgents
- [ ] Step 4: animations and transparency off; solid wallpaper
- [ ] Step 5: widgets, Siri, Handoff and Screen Time off
- [ ] Step 6: Memory Saver on; extensions trimmed; `brave://gpu` hardware accelerated
- [ ] Step 8: sleep on; battery not run flat
- [ ] Step 9: security updates decided on purpose
