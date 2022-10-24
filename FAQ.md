# What's my console's IP address?
**Go to Settings -> Network -> View Connection Status.**

### PS4:
![ps4_ip](https://user-images.githubusercontent.com/8524741/196730570-a966a8e4-ba44-49da-968b-729c3d95e28c.png)

### PS5:
![ps5_ip](https://user-images.githubusercontent.com/8524741/196730588-11fa2fba-ffbc-40dc-acb5-fd0fc46cc5ad.png)

**This might show as "Automatic" if you have no internet connection.**<br>
Ensure you can actually boot the game up, then check again.

# What does "Current State" mean?
**This is what ClubmanSharp believes to be the current "menu" state of the game.<br>**
As it does not use pixel checks, it must use the changes in received data to determine what's happening.<br>
The states are:
- Pre Race (the menu with Start, Settings and other options)
- Race (driving on track)
- Race Paused (the game is paused while driving on track)
- Race Result (after crossing the finish line: receiving credits, Daily Workout tickets, etc.)
- Replay (the replay that is shown after finishing the race and receiving rewards)
- Post Race (the menu with Replay, Retry and Exit options)

If the "Current State" does not match what is happening on screen, report this in an issue alongside a screenshot of your game (ie. the Remote Play window).<br>
In future updates, ClubmanSharp may be able to recover from this with your help.

Sometimes due to network issues or the delays being too short, the bot will get stuck on the Post Race screen.<br>
This will start Stuck Detection (Stk) mode, where 3 states attempt to resolve this situation:
- Stk Unknown (state believed to be Pre Race or Post Race, attempting Pre Race)
- Stk Post Race (attempt failed, so we're trying Post Race now)
- Stk Pre Race (now trying Pre Race after we were Stk Post Race)

If the game stays stuck, the bot will give up and show an error message.<br>
However, most of the time, this sequence should resolve the situation.

# What does "Estimated Credits" mean?

As it does not use pixel checks, ClubmanSharp has no way of knowing if it acquired a Clean Race Bonus.<br>
As such, this value is:<br>
`(1st Place race reward + (Clean Race Bonus × estimated Clean Race Bonus success chance)) × races completed`<br>
`(70,000 Cr + (35,000 Cr × 94%)) × races completed`

# I keep losing the Clean Race Bonus!

First, try rerolling your AI grid by exiting the event and reentering.<br>
If you've done that multiple times and you keep getting bad AI, you can reduce the Max Throttle setting to artificially slow the bot down so that it doesn't lap the AI near the end of the race.<br>
I recommend using a value of 250.

# I got an error!
## Failed to start Simulator Interface client ... Could not parse IP Address.
**Make sure you've entered your PlayStation's IP address correctly.**<br>
At the top of the FAQ is a guide to finding it, if you don't know what it is.<br>
If you've somehow deleted the IP entirely and don't know which box this is: it's the one to the left of the Start button!

## Failed to start Simulator Interface client ... Expected packet size to be 0x128.
Either:<br>
- you're trying to connect to something that isn't your PlayStation
- something's gone wrong with the connection to your PlayStation
- you don't have GT7 open and some other PlayStation game is using the same ports

**Verify the IP address matches your console and press Start again.**

## Failed to start ViGEm client ... VigemBusNotFoundException was thrown.
**You don't have ViGEm installed (or your version is out-of-date).**<br>
Install the latest version here:<br>
https://github.com/ViGEm/ViGEmBus/releases

## Failed to start ViGEm client ... VigemAlreadyConnectedException was thrown.
**Something else is using ViGEm.**<br>
Make sure you've only got one instance of ClubmanSharp open.<br>
If the tool showed an error pop-up recently, you may need to restart it.

## Failed to start ViGEm client ... VigemBusVersionMismatchException was thrown.
**You're using an out-of-date version of ClubmanSharp.**<br>
Update to the latest version of the tool.

## Error during Simulator Interface client update ... Simulator Interface already started.
**Wait a few seconds, then try again.**<br>
If the tool showed an error pop-up recently, you may need to restart it.

## Error during Simulator Interface client update ... Expected packet size to be 0x128.
Either:<br>
- you're trying to connect to something that isn't your PlayStation
- something's gone wrong with the connection to your PlayStation
- you don't have GT7 open and some other PlayStation game is using the same ports

**Verify the IP address matches your console and press Start again.**

## Error during Simulator Interface client update ... SocketException was thrown.
Something's bound to the ports ClubmanSharp is trying to use for communicating with your PlayStation.<br>
**Make sure you've only got one instance of ClubmanSharp open.**<br>
If the tool showed an error pop-up recently, you may need to restart it.

## Unexpected error sending driver inputs to ViGEm ... OverflowException was thrown.
Something's gone wrong with the connection to your PlayStation and some received data was corrupted.<br>
Improving your network stability by switching to a wired connection may help.<br>
**Otherwise, you'll just have to hit Start and hope it doesn't happen again.**

## Couldn't determine game state. Open the pre-race menu before starting.
**Hit Start only when you're in the Tokyo Clubman Cup Plus pre-race menu.**<br>
The cursor can be on any option.<br>
ClubmanSharp may work when starting on other screens, but this is not recommended.

(This menu is also called the "Quick Menu" in the GT7 Online Manual.)<br>
https://www.gran-turismo.com/world/gt7/manual/race/01

## Unexpected menu state change. Unable to determine game state.
If you're using Custom Menu Delays, they may be set too low.<br>
**Try using the default Menu Delays for your console, which should work for almost all users.**

Alternatively, it may be that some inputs were dropped by PS Remote Play.<br>
Improving your network stability by switching to a wired connection may help.<br>
**If using the default delays, you'll just have to hit Start and hope it doesn't happen again.**

## Invalid delay of ...
**Type only numbers into the delay boxes. :)** <br>
If you're having a genuine issue with being unable to input, it may be due to your locale or keyboard layout?