<h1><img src="docs/banner.png" alt="Switchback" width="100%"></h1>

Hill workouts for the Peloton Bike+. Pick a distance and a route, and the bike's resistance rises on the climbs and eases on the descents while you ride a virtual road.

**[Download Switchback 0.32.0](https://raw.githubusercontent.com/antgash/switchback-app/main/downloads/switchback-0.32.0.apk)**

> **Switchback isn't made, endorsed or supported by Peloton, and has no connection to Peloton or Grupetto.** Peloton and Bike+ are trademarks of Peloton Interactive, Inc.

![Choosing a route](docs/home.png)

## What it does

- **Automatic resistance that follows the hills.** It moves one level at a time and never goes above the limit you set. It's off until you turn it on.
- **Routes for any distance.** Five are always there, and six fresh ones run from easy to hard. Shuffle the fresh ones, or save one you like.
- **Pixel art scenery.** Ride through sunny countryside, along a tropical beach and into the jungle, or past yetis, skeletons, robots in a ruined city, or orcs, elves and wizards below a dragon's volcano.
- **A finish line for every ride,** with a cheering crowd to match the scene.
- **Just the view.** Hold a finger on the road and everything but the scenery fades away. One tap brings it back.
- **Music and sound effects for every scene.** They go quiet while a video or other music plays.
- **Video while you ride.** Open another app and the ride shrinks to a slim, see-through bar on top.
- **Up to seven rider profiles,** each with their own pixel character, settings, routes and ride history by week and day.
- **Ride files** saved on the bike in `Download/Switchback`, in the TCX format that Strava and others can import.

## Scenery

![A ride through several sceneries](docs/ride.gif)

Pick a different one whenever you like, even in the middle of a ride. No two rides look the same.

<!-- scenes -->
| | |
|---|---|
| ![Sunny day](docs/scene-sunny-day.png)<br>**Sunny day** | ![Tropical coast](docs/scene-tropical-coast.png)<br>**Tropical coast** |
| ![Yeti woods](docs/scene-yeti-woods.png)<br>**Yeti woods** | ![Dragon volcano](docs/scene-dragon-volcano.png)<br>**Dragon volcano** |
| ![Graveyard](docs/scene-graveyard.png)<br>**Graveyard** | ![Robot wasteland](docs/scene-robot-wasteland.png)<br>**Robot wasteland** |
<!-- /scenes -->

## Riders

Everyone picks their own name, character and color.

| | |
|---|---|
| ![Who's riding?](docs/riders.png)<br>**Who's riding?** | ![Choosing a character and color](docs/rider-icons.png)<br>**13 characters, 16 colors** |
| ![Ride history](docs/my-rides.png)<br>**Ride history** | |

The riders and rides in these pictures are made up.

## What you need

- A **Peloton Bike+**. The original Bike can't change its own resistance, and Switchback hasn't been tried on it.
- **[Grupetto](https://github.com/doudar/grupetto)** on the bike. Switchback uses it to read your pedaling and set the resistance.
- **[OpenPelo](https://github.com/doudar/Openpelo)** on a computer, and a USB data cable, to install both apps the first time.

## Install

1. On the bike, turn on **USB debugging**. OpenPelo's **Developer Mode Guide** shows how. Connect the bike to your computer and tap **Allow** on the bike.
2. In OpenPelo, install **Grupetto** if you don't have it. Open it on the bike once and allow what it asks for.
3. [Download Switchback](https://raw.githubusercontent.com/antgash/switchback-app/main/downloads/switchback-0.32.0.apk) to your computer.
4. In OpenPelo, click **Install local APK** and choose that file.

## Set up Grupetto

1. In Grupetto's settings, turn on **Network / DirCon** and **Bike+ ERG**, and leave Grupetto running.
2. Close other apps that control the bike, such as Zwift, QZ or Gregario. Only one should control the resistance at a time.
3. Open Switchback. The top of the screen should say **Connected to Grupetto**.

## Your first ride

1. Open **Settings** and tap **Ride the bike check**. It's one mile and never sets the resistance above 35.
2. Turn on automatic resistance and keep a hand near the knob. Turning the knob makes Switchback stop adjusting until you tap **Resume auto**. **Stop auto** also stops it.
3. If hills feel too easy or too hard, change **Flat road resistance**, **Hill strength** and **Resistance limit** in Settings.

**This app moves the bike's resistance motor.** Automatic resistance, taking over with the knob and turning auto back on have all worked on a real Bike+. Start gently, and use the app at your own risk.

## Updates

You don't need the computer again. In Switchback, open **Settings** and tap **Check for updates**. If there's a new version, tap **Download**. Switchback gets it from this page, checks it and opens Android's installer, where you tap **Install**. The first time, Android asks you to allow Switchback to install apps.

Your riders and rides stay. Don't uninstall the old version first, because that erases them.

## Permissions

- **Install unknown apps** is only used for updates.
- **Display over other apps** is needed for the ride bar on top of a video.
- **Notification access** is optional. Android requires it to show song names. Switchback doesn't read your notifications.

## Support Switchback

Switchback is free, and every feature works whether or not you chip in. If you enjoy your rides and want to help, you can leave a tip on Venmo:

<a href="https://venmo.com/u/switchback-app"><img src="docs/support.png" alt="Support Switchback on Venmo" width="255"></a>

## Using and sharing

Switchback is free to use, but it is **not open source**. You may install and ride with it. You may not copy, change, republish or reuse the app or its artwork. To share it, send people the link to this page. See [LICENSE](LICENSE).

The app contains no third-party code, fonts or artwork.
