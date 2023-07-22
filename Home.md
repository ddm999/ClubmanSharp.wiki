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

## Update for GT7 Version 1.32+
All tunes listed here are now up to date and working.<br>
Due to suspension changes, collisions with walls slow the cars down much more than previously. This causes turn attempts to be exaggerated.  All tunes will NOT use the steering angle adapter kit.  It is not recommended to use or keep Steering Angle Kits installed.<br>
WRX Tune updated for 1.32+. It was the only car to have its PP affected by the steering wheel fix.

## Update for Remote Play v6.0
**Remote Play v6.0 currently does not work with ViGEmBus**, the virtual controller system that ClubmanSharp uses.<br>
ClubmanSharp v1.1.1+ has a built-in system to find and replace the executable with a patched v5.5 executable: this will **look exactly the same as v6.0** (all version numbers are patched) but will correctly work with ClubmanSharp.

Be sure to actually read all the information that the program gives to you.<br>
If the overwrite fails, there will be a RemotePlay.exe in ClubmanSharp's folder.<br>
You can move this over the top of your Remote Play install (by default, this is "C:\Program Files (x86)\Sony\PS Remote Play") to manually install the patched version.

If this still doesn't work, you can install Remote Play v5.5 and patch it yourself. The 5.5 Installer and Patcher are linked below:<br>
[Installer](https://cdn.discordapp.com/attachments/1003642204960596069/1086311244643975339/remote-play-5.5.0.08250-installer.exe)<br>
[Patcher](https://github.com/xeropresence/remoteplay-version-patcher/releases)<br>
Uninstall your current version of Remote Play, install 5.5 & run the patcher on it.

Note: a patched v5.5 will appear in all places (even Windows) as v6.0! The only way to know if you have a working patched version is to try it.

## Remote Play alternative
**If you have issues using Remote Play, you can [try using Chiaki instead](https://sr.ht/~thestr4ng3r/chiaki/#installing).**<br>
Chiaki is an open-source alternative to the official Remote Play client.<br>
However, support for installing and setting up Chiaki will not be provided here.

## Usage guide
**ClubmanSharp requires [the latest ViGEmBus, available by clicking here.](https://github.com/ViGEm/ViGEmBus/releases)**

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
Click on the car's name to view the setup required.
- [[Lancer Evolution IV GSR '96|Evo-IV-'96]] (expected laps 1m14s to 1m21s)
  - (only available from Used Car Dealership)
- [[Mitsubishi GTO Twin Turbo '91|GTO]] (expected laps 1m16s to 1m24s)
  - (only available from Used Car Dealership or rewarded from all Golds on B Licence)
- [[Subaru WRX STI Type S '14|WRX]] (expected laps 1m16s to 1m24s)
  - (available from Brand Central)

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