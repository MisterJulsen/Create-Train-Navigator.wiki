# The Navigator
This item is one of the core features of this mod. It is inspired by the DB Navigator, which is an app in Germany, where among other things, you can get possible train connections in your world between two train stations. The route suggestions also contains additional information such as departure times (with real-time display), stopovers, transfers (with transfer times), departure platforms and much more information.
To open it's menu, simply `right-click` the item.

## The main UI
If you first open the menu, you will see two input boxes at the top and one (or two) buttons at the bottom (beside the close button).

If you click in one of the input boxes you will get a list with suggestions which contains all track stations in your world that are being used by trains. By default every single track station is treated as one single train station. But this can be changed, as explained [here](https://github.com/MisterJulsen/Create-Train-Navigator/wiki/Global-Settings).

To search for a route, you first have to select a starting station, which must be entered in the first input box. If you don't know which station you are currently at, you can simply click on the position button next to the first input field to automatically fill it with the station closest to your current position.
After that you choose your target destination in the second input box and click on "Search".

If there are possible train connections ([the trains must be valid](https://github.com/MisterJulsen/Create-Train-Navigator/wiki/Train-validation) and have run at least one cycle), then suggestions will be displayed in the gray area below. By default the entries are sorted by departure time.

## Detail view and HUD overlay

If you want to know more about a specific connection, you can click on one of the entries and you'll get a detail view of that suggestion. There you can find all stopovers, transfer (with transfer times), departure platforms and details about the trains. At the top you will find a timer which shows the time to the next major event for example start of your journey or the next transfer.
If your train is delayed or you will miss your transfer, it is also shown in this screen.

> [!IMPORTANT]
> Strictly speaking, the times shown are the arrival times of a train. Therefore, if a train stops for a longer period of time (e.g. 1 minute), it appears to be delayed. But this delay expires again for all following stops as soon as the train continues its journey on time.

To save the connection and put it on your HUD so you never lose sight of it, you can click on the bookmark icon at the bottom. A small window will then be displayed on your HUD, which not only shows the route with real-time data, but also important events such as transfers, potential platform changes and more. To change the appearence of the overlay, press `CTRL + R` (you can change the key in the Minecraft settings). You will get a window with some customization options:
- **Display position:** _The position on your screen where the window should be displayed. Default: top left corner._
- **Scale:** _The size of the window depends on Minecraft's GUI Scale, but can be resized independently using this option._
- **Notifications:** _When enabled you'll get toast notifications about important events, such as transfers, delays, platform changes, etc._
- **Narrator:** _When enabled, the narrator will announce important events (which may differ from the notification events), for example the next stop, transfers, etc._

> [!NOTE]
> The settings are saved on the client side and are world/server independent.

> [!IMPORTANT]
> If you have completed your journey, the overlay won't disappear by itself. To remove the overlay at any time, open the options and click the delete button.

## Search settings
In the main UI of the navigator you'll find a button at the bottom with a filter icon. If you click this, the search settings menu will open.
In here you can adjust your search results. For example, you can set the minimum transfer time that should be available when changing. For example, if the value is 1 hour, only connecting trains that depart after the selected transfer time will be selected.
You can also choose which train groups should be used and which should not (if defined). Let's say there is a train group "Subway" and you deactivate this group, then no subways will be suggested in your search results.

 ## Global settings
> See [Global Settings](https://github.com/MisterJulsen/Create-Train-Navigator/wiki/Global-Settings).