![DailyHuntMarks](https://user-images.githubusercontent.com/9083275/172273329-1331e130-db9b-44f9-88b3-d4f1b1c9d5f8.png)

### Description
Daily Hunts are low rank hunts that are available each day

These hunts involve killing a specific number of fairly common enemies

### Automation Information
Hunt data is tracked by observing changes in the games stored data

If DailyDuty was not installed when you obtained a hunt mark then it can not be tracked correctly

### Technical Information
While the data is always in sync with the game, the game does not clear this data on reset

Instead, it only clears the data when you pick up the new hunt mark item

DailyDuty will reset its copy of the tracked data each week and attempt to start tracking when a new hunt mark is picked up

# Status
![image](https://user-images.githubusercontent.com/9083275/172273502-1c6736c6-54e2-4133-b755-9b24b63bb107.png)

### Current Status
Displays the status of each tracked daily hunt

Only the hunts selected in the `Options` tab will be displayed

### Hunt Quick Access

Once you have acquired hunt bills additional information will be displayed on the status page

All of the hunt bills for each expansion will be grouped together under the expansions header

Each hunt bill will display the name of the ***next sequential target*** for that hunt bill, the location for that target, and a teleport button to teleport to the first listed aetheryte for that area.

This feature is intended to not be "intelligent"
* It will list the targets simply in the order they are listed on the hunt bill, this may cause you to have to backtrack
* The teleport will only take you to the first aetheryte listed for the named map, sometimes that map won't have any aetherytes
* The teleport will not attempt to find the closest aetheryte to your target

DailyDuty goal is to tell you to accomplish your daily tasks, it is not intended to tell you ***how*** to do your tasks, that's for you to discover what works best for you!

# Options
![image](https://user-images.githubusercontent.com/9083275/172274102-cca16767-decf-4c31-81dd-67bea65c166a.png)

### Tracked Hunts
You can select and unselect which hunts you wish to track for notifications

### Expanded Todo Display
***Only effects the Todo Window***

When enabled will display each individual incomplete tracked hunt in the Todo Window