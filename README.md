# X-Orbital

Spacecraft for X-Plane 12. Launch Falcon 9 and Crew Dragon from Kennedy Space Center to the International Space Station, fly Starship from Starbase and bring both stages back to the tower, send Orion around the Earth on SLS, or bring the Space Shuttle back to the runway at Kennedy. One setup installs the spacecraft, the launch sites, the view from orbit and the mission cameras.

**[Download the latest version](https://github.com/Devinci297/X-Orbital-Releases/releases/latest)** · free · X-Plane 12.4.4 or newer · Windows, and a beta for Mac

![Falcon 9 with Crew Dragon climbs past the tower of LC-39A](pictures/falcon-9-lifts-off.jpg)

## Install on Windows

1. Download the file that ends in `Setup.exe` and close X-Plane.
2. Open the file. Windows may say that it doesn't know the publisher, because the setup isn't signed. Choose **More info**, then **Run anyway**.
3. Check the X-Plane 12 folder that setup has found and select **Install**.

## Install on a Mac (beta)

**The Mac version is still 1.0.0, and it has never run on a real Mac yet.** It has Falcon 9 with Crew Dragon, Starship, their launch sites and the view from orbit. SLS, Orion, the Space Shuttle, the mission cameras and the timeline that you can drag are only in the Windows version so far. Parts of it may not work. If you try it, please [tell us how it went](https://github.com/Devinci297/X-Orbital-Releases/issues).

You need macOS 12 or newer, on Apple silicon or Intel, and 2 GB of free space.

1. Download `X-Orbital-1.0.0-Mac.zip` from the [page of 1.0.0](https://github.com/Devinci297/X-Orbital-Releases/releases/tag/v1.0.0), close X-Plane and open the ZIP.
2. Double-click **Install X-Orbital**. macOS blocks it the first time, because X-Orbital isn't registered with Apple. Click **Done**, not **Move to Trash**.
3. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to the line about Install X-Orbital.
4. Check the X-Plane 12 folder that the installer has found and click **Install**.

To check a download first, on Windows or on a Mac, compare it with `SHA256SUMS.txt` on the page that it comes from.

## First flight

| Spacecraft | Aircraft in X-Plane | Launch pad |
| --- | --- | --- |
| Falcon 9 and Crew Dragon | X-Orbital Falcon 9 | X39A, Kennedy Space Center LC-39A |
| Starship | X-Orbital Starship | XSB2, Starbase (or XSB1) |
| SLS and Orion | X-Orbital SLS | X39B, Kennedy Space Center LC-39B |
| Space Shuttle | X-Orbital Space Shuttle | X39A, Kennedy Space Center LC-39A |

Load the aircraft on its pad and start the launch from its entry in the **Plugins** menu. The two pads of LC-39 change with the spacecraft that you load.

With Falcon 9 and Starship, move the mouse to the left edge of the screen for the mission cameras. Drag the timeline at the bottom of the picture to go to any moment of the flight.

## Recommended extra

[X-Plane Map Enhancement](https://www.aiflygo.com) puts satellite imagery on the ground around the launch pads. It is a separate add-on by another developer with a free version, and X-Orbital works without it. The pictures here were taken without it.

## Pictures

| | |
| --- | --- |
| ![The Space Shuttle climbs out of its smoke at LC-39A](pictures/shuttle-lifts-off.jpg) The Space Shuttle lifts off | ![Discovery above the clouds with its payload bay open](pictures/shuttle-in-orbit.jpg) Discovery in orbit |
| ![Discovery on its main wheels while the drag chute opens](pictures/shuttle-touches-down.jpg) Back on the runway at Kennedy | ![SLS leaves the mobile launcher at LC-39B](pictures/sls-lifts-off.jpg) SLS lifts off with Orion |
| ![Both solid boosters fall away from SLS](pictures/sls-boosters-leave.jpg) The solid boosters leave SLS | ![Orion under three parachutes above the sea](pictures/orion-under-parachutes.jpg) Orion before its splashdown |
| ![Crew Dragon a few metres in front of its docking port](pictures/dragon-near-the-station.jpg) Crew Dragon at the space station | ![The touchscreens in the cabin during the docking](pictures/dragon-cabin.jpg) Dragon's cabin with its touchscreens |
| ![A Falcon 9 booster lands on the drone ship](pictures/booster-on-the-drone-ship.jpg) The booster lands on the drone ship | ![Crew Dragon floats in the sea](pictures/splashdown.jpg) Crew Dragon after its splashdown |
| ![Starship clears the tower of Pad 2](pictures/starship-lifts-off.jpg) Starship clears the tower | ![Super Heavy between the arms of the tower with its engines burning](pictures/super-heavy-in-the-arms.jpg) Super Heavy returns to the tower |
| ![The storyboard at the left edge of the screen beside a climbing Falcon 9](pictures/camera-storyboard.jpg) The storyboard of the mission cameras | ![The Starship factory from the air](pictures/starbase.jpg) The factory at Starbase |

All pictures were taken in X-Plane 12.

## Update

X-Orbital looks for a new version when X-Plane starts, at most once a day. Choose **Update** in the notice, and it downloads right away and installs after you close X-Plane. You can also use **Check for updates** in the Start menu under X-Orbital. On a Mac, open X-Orbital in the Applications folder of your home folder. Or download the new version here and run it.

Liveries, settings and other files that you added stay. The check only reads a version file on this page and sends nothing about you or your computer.

## Uninstall

**Windows:** open **Settings > Apps**, find X-Orbital and choose **Uninstall**.

**Mac:** open X-Orbital in the Applications folder of your home folder and choose **Remove**.

## Problems

Open an [issue](https://github.com/Devinci297/X-Orbital-Releases/issues) and attach `Log.txt` from your X-Plane folder. X-Plane overwrites it at the next start, so copy it first.

X-Orbital is a fan project. It is not affiliated with or endorsed by SpaceX, NASA or Laminar Research. See the [credits](CREDITS.txt).
