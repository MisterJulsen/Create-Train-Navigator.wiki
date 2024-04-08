# Advanced Displays
Advanced displays are improved variants of the display board with expanded features, especially in relation to trains and train stations. They do not require any form of energy and can therefore be used in a variety of ways.

- The displays are available in different versions that are not compatible with each other, but they all work equally.
- Depending on the settings, the displays can also be used on trains.
- The displays connect horizontally to a width of up to 16 blocks and depending on the setting also in height. (except small advanced display - this can only be 1 block high)
- The displays can be colored using dye and can be made glow using glow ink.
- The content can be displayed front, back or on both sides.
- To edit the block you have to `right-click` with a wrench.

## Types
There are 3 different variants and 2 areas of application:
- **Train destination display (used on trains):** _These displays are intended for use on the outside of trains as they show the train name (line name) and the final stop (destination). Depending on the settings, stopovers, carriage number and other information relevant to outside passengers are displayed._
- **Passenger information display (used on trains):** _Shows information for passengers on the train, e.g. next stop, exit direction, train name and destination, but also speed, time and route._
- **Platform display (used on platforms):** _Shows departing trains, with time, train name and final stop (destination), as well as intermediate stops and other information._

> [!IMPORTANT]
> You may not see what you want immediately after setting up the display. See "Troubleshooting" below to learn about possible problems and how to solve them. Sometimes you just have to wait a little until everything warms up.

## Level of details
For any of the three types there are three levels of detail:
- **Simple**: _Only the most important information will be shown._
- **Detailed:** _The most important information with additional details will be shows (e.g. stopovers)._
- **Informative:** _All information will be shows with additional details that may be interesting._

## What is displayed?

> [!IMPORTANT]
> The end of the route is calculated by repetitions in the schedule. If a train has the current route `A, B, C, B, ...`, then `C` is assumed to be the final stop and the stopovers are `B`. There is currently no way to change this behaviour.

The displays can show the following information:
- Current world time
- Train name (as the name of the line)
- Schedule title (as the final destination)
- Departure time of the train (approximated)
- Stopovers (all stations the train will stop at until the final destination)
- Platform name (defined in the train station tag)
- Train speed
- Carriage index
- Current date (Minecraft day and the current world time)

## How to display data on the displays
If you want to use the display as a platform display, you need to connect it to a display link to a track station. There you then have to select the “Advanced displays” mode in the display link for it to work. In addition to the filter known from Create's display boards, you can also adjust other things, such as column width of the train name.

If you use the displays on your train, you don't need to do anything. The display automatically gets the data from the train, if the train is valid. Learn more about train validation [here](https://github.com/MisterJulsen/Create-Train-Navigator/wiki/Train-validation).

## Troubleshooting
- After a train has been freshly assembled, it must first run one cycle before the displays show everything correctly. This also applies if the world or server has been restarted. Until then, "Out of service" or false information will be displayed.
- The display will show "Out of service" or nothing if the wrong type is selected for the wrong purpose. You cannot use platform displays on trains and train displays on platforms (or outside of contraptions).
- Make sure your train is valid. Invalid trains won't be tracked by the navigator. Learn more about train validation [here](https://github.com/MisterJulsen/Create-Train-Navigator/wiki/Train-validation).