Schedule sections allow you to divide a train's schedule into several small parts. For each of these sections, you can then define your own settings that influence the navigation and behavior of the train. This feature also makes it possible to specify the final stop by yourself that should be shown on the displays or in the navigator as the train destination.

## Usage
Train sections are defined in the schedule and must always be added **before** the start station. If the first stop of a section is also the final stop of the previous section, the `Include start of next section` option must be activated in the previous section's settings.

#### Example
In the following route:
`A B C D E F G`
- There should be a section with `A B C` and `D E F G`.
> In this case, a new section must be created before `A` and `D` without any further settings. It is important to note that there will be no train connection between `C` - `D` or `G` - `A`, as these are not any sections. Since `C` is the final station and `D` is the beginning, you cannot get from `C` to `D`.
- To avoid this problem, you can include `D` in both sections. So you now have a section `A B C D` and `D E F G` (`D` is both, the final station and the start station).
> The new section must be defined **before** `D` (because `D` should be the start station) and the `Include start of next section` option must be activated in the previous section so that `D` is included in the previous section as the final station. Since `D` is now the end and the start at the same time, you can navigate via the station, although a transfer is necessary, since the train ends in `D`.
If you want to do the same with `G` - `A` (so that `A` is the final station and the start station) the entry for this section must be created before `A` or after `G`. 

## Exclude train sections
You can also use sections to hide trains for a certain section (e.g. when driving to the depot). To achieve this, simply create a new section and deactivate the `Navigable` option (All other options are irrelevant here, but can also be deactivated). If you want the train to be usable again, create a new section before the start station with `Navigable` activated.

## Train Groups and Train Lines
When starting a train section, train groups and train lines can be assigned to the trains, which then change the appearance of the train. More details about these two features on their respective help pages.

## Default behaviour
In schedules that do not define their own sections, there is still a default section that is added internally at the very beginning and with the option `Include start of next section` is activated. Trains without sections show the first stop in the train schedule as the final stop and the starting stop.
