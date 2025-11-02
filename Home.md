[Latest ClubmanSharp Release](https://github.com/ddm999/ClubmanSharp/releases/latest)

### Update for GT7 1.59+
Tunes have been updated for 1.59+.

## Info
Developed with tunes and tips provided by [Photon-Phoenix](https://github.com/Photon-Phoenix)<br>
Using the GT7 SimInterface found & documented by [Nenkai](https://github.com/Nenkai)<br>
Based on Clubman+ by igoticecream<br>
Special thanks to the PSNProfiles GT7 and GT Modding Community discord servers<br>

As well as all beta testers, including:<br>
• Madonna Faith<br>
• TheScythed<br>
• likes2stare<br>
• BraveBear<br>

### Update for Remote Play v6.0+
Remote Play v6.0 and future do not work with the virtual controller system that ClubmanSharp uses.<br>
Therefore, ClubmanSharp v1.2.0 has a built-in system to replace the required Remote Play files with the v5.5 version, modified to report as version 100.<br>
This allows the program to pass the version check, and it still works fine.<br>
You can run the built-in patcher from the startup page in ClubmanSharp.

If the patch does not seem to work, it may leave the patch files in the ClubmanSharp directory.<br>
You can follow the steps below for manual patching with the files downloaded by ClubmanSharp.

You can manually patch by installing the latest version of Remote Play and then overwriting the files in its install directory (usually located at "C:\Program Files (x86)\Sony\PS Remote Play") with the files from the following zip:<br>
[Zip with patch files to overwrite those in the installation directory](https://gt-mod.site/PS_Remote_Play_v550_patch.zip)

### Remote Play alternative
**If you have issues using Remote Play, you can [try using Chiaki-ng instead](https://github.com/streetpea/chiaki-ng/releases/latest).**<br>
Chiaki-ng is an open-source alternative to the official Remote Play client<br>
Installation files for Windows are labeled MSYS2-installer.exe. Both arm64 and x86-64 packages are available.<br>
Support for installing and setting up Chiaki-ng will not be provided here, however, [there is an official setup guide](https://streetpea.github.io/chiaki-ng/).<br>
<br>

## Usage guide
**ClubmanSharp requires [the latest ViGEmBus, available by clicking here.](https://github.com/nefarius/ViGEmBus/releases/download/v1.22.0/ViGEmBus_1.22.0_x64_x86_arm64.exe)**

ClubmanSharp uses the Tokyo Expressway Clubman Cup **Plus** event, _not_ the Japanese Clubman Cup 550 event.<br>

Performance cannot be guaranteed with unsupported tunes.<br>
Verify you've got everything in the tune correct if you are above the PP limit, or are getting very slow laptimes.

**New in 1.1.0**: You can now set your confirm button to be Cross (X) or Circle (O) in the app natively without changing PS4 settings.
Asia region PS4 systems use Circle (O) by default to navigate menus. The confirm button can be changed from Cross (X) to Circle (O) via the Settings tab inside the ClubmanSharp window.

You must set Pedal Controls to R2/L2, Steering to Left Stick, and Nitrous to R3 button.<br>
Other controls don't matter.<br>
Automatic gearing assist is required.<br>
TCS 0, ASM off, Countersteer Assist off, Controller Steering Sensitivity 10 will all help the bot go as fast as possible.

Some sets of AI may be too slow (causing contact on the last lap) or too fast (causing contact at turn 1), leading to the bot losing the Clean Race Bonus due to a heavy side-on-side car impact.<br>
If you notice this happening, leave the event and reenter to re-roll the AI grid.<br>
As this tool does not use pixel checks, it cannot inform you when it doesn't achieve a Clean Race Bonus.<br>
Latency or other issues with your Remote Play setup may cause issues.

**Turn on a password requirement for PlayStation purchases** before using any script or tool.<br>
You must start Remote Play with no controller connected to your PC.<br>
**You can minimise Remote Play** as of the current version.<br>
Enter your PS4/PS5's local IP address and hit Start while on the Tokyo Clubman+ pre-race menu.

**It is recommended to use HidHide** to prevent the emulated controller interacting with the desktop:<br>
https://github.com/ViGEm/HidHide/releases<br>
This tool can be used to hide the emulated controller from all applications except PS Remote Play.

**After GT7 has been open for more than 1 day, you may experience issues due to game lag. Close and reopen the game to solve this.**

**[[For additional information, click here to see the FAQ.|FAQ]]**

**[[If an error occurs while running, you can get details on what to do by clicking here.|Resolving-Errors]]**

## Supported tunes
Only the specific parts and tuning setup listed are definitely supported!<br>
Click on the car's name to view the setup required. Cars are listed from fastest to slowest.
- [[Suzuki Jimny Sierra JC '18|JimnySierra]] (expected race time ~6:16-6:20)
  - (available from Brand Central - **Collector Level 50 required**)
    - Depending on the grid of opponents, this tune may require adjusting the throttle slider in the settings tab to keep Clean Race Bonus. Most lineups will cause the Sierra to collide into P5 near the end of the race, possibly losing CRB.
- [[Suzuki Jimny XC '18|JimnyXC]] (expected race time ~6:29-6:32)
  - (available from Brand Central - **Collector Level 50 required**)
- [[Mitsubishi Lancer Evolution III GSR '95|Evo-III]] (expected race times ~6:33)
  - Race times are inconsistent with this vehicle. 6:28-6:35 is common but overall slower than the Jimny XC while being faster than the Impreza.
- [[Subaru Impreza Coupe WRX Type R STi Ver.VI '99|Impreza]] (expected race time ~6:36-6:38)
  - (only available from Used Car Dealership)
- [[Subaru WRX STI Type S '14|WRX]] (expected race time ~6:42-6:44)
  - (available from Brand Central or rewarded with 3rd place or higher on Trial Mountain Circuit during Menu Book 19: Japanese Rally Base Cars)

## Upcoming feature roadmap
[See upcoming milestones here.](https://github.com/ddm999/ClubmanSharp/milestones?direction=asc&sort=due_date&state=open)

## Licensing
This project is licensed under the European Union Public License 1.2 (EUPL-1.2).<br>
This is a copyleft free/open-source software license. (This is not legal advice.)<br>
Full terms can be found at:<br>
https://github.com/ddm999/ClubmanSharp/blob/main/LICENSE

This project uses the C# ViGEm bindings available at https://github.com/ViGEm/ViGEm.NET <br>
These bindings are licensed under the MIT license.<br>
Full terms can be found at:<br>
https://github.com/ViGEm/ViGEm.NET/blob/master/LICENSE <br>

All developers of this project are not affiliated with Polyphony Digital or Sony Interactive Entertainment.