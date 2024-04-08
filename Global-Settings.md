# Global Settings (admin feature)
Depending on the server settings and your permission level on the server, you will see a button with a gear to edit the global settings. The Global Settings are the main feature for organizing the navigator on the server side for everyone. There you can create station tags or trian groups, but also exclude trains or track stations.

> [!IMPORTANT]
> By default, every player can edit the global settings (permission level: 0). However, if you run a larger server or want to prevent any player from messing up the settings, then you can reserve the feature only for operators (e.g. level 4). The permission level can be changed in the server config.

> [!CAUTION]
> If you change the name of a track station or a train, this will not be applied to the global settings, similar to the train schedules. Please note that without adjustment this may affect the search results and suggestions in the navigator.

## Train Station Tags
When you open the Navigator and search for a route, you will notice that each track station is listed individually and unrelated to each other in the suggestions. This is a big problem, especially for multi-platform train stations with transfer options.
To fix this, there are so-called train station tags. A tag is a summary of several track stations, which are then treated as a single station.

So if you have the track stations "MyStation 1" (as platform 1), "MyStation 2" (as platform 2) and "MyStation 3" (a platforms 3), you can create a tag "My Station" and add all of the above tracks to that tag. You can then simply search for "My Station" and if you want to change at this station (e.g. from platform 1 to platform 2), then the navigator will be able to suggest transfers, since both track stations involved are in the same tag.

Once you have created a new tag, you can add track stations by clicking the `+` in the specific entry. The name of the track station must then be entered in the first of the two text fields and any platform name must be entered in the second field. Even if your station only has one platform, something needs to be entered (e.g. `1`).

The tags names and platform names can be changed at any time. However, the name of a track station cannot. To do this, simply delete the old entry and create a new one with the new name of the Track Station.

> [!NOTE]
> The name of the tag can be anything you like. If all track stations are called "MyStation X", you can still name the tag "Super Deluxe Train Station".

> [!IMPORTANT]
> The navigator can only suggest transfers if tags are used. If you have built a train station with 5 platforms where you could theoretically change trains, you first have to define tags to tell the navgator which track stations belong to this train station so that it then knows that you can change trains between all the track stations.

## Train Groups
Train groups can be used to group individual trains or train lines. For example, if you have subways, regional trains and long-distance trains, you can create a group for each train type and then assign the corresponding trains to the groups. The users of the navigator can then specifically select which train groups they want to use and which not in the search settings. If someone only wants to travel with regional trains, but not subways, then this player can deactivate subways and long-distance trains if train groups have been defined for them.

> [!IMPORTANT]
> Trains are assigned by their name. So if there are several trains with the same name (e.g. RE1), then all trains with that name (e.g. RE1) are affected and not just one. It is assumed that trains with the same name serve the same line and should therefore be treated the same.

## Blacklists
There are two blacklists in which track stations and trains that should not be taken into account by the navigator, can be excluded. For example, you can prevent players from having to travel on a freight train or from having to get on or change trains at any track station in the middle of the void that was only placed for technical reasons. You can also hide track stations in the suggestions that should not appear there. Blacklisted trains and track stations are treated as they don't exist.

> [!IMPORTANT]
> If a track station is blacklisted, that does not mean that a train is not allowed to stop there. This station is just not taken into account by the navigator.