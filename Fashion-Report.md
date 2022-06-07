![FashionReport](https://user-images.githubusercontent.com/9083275/172272451-1898e57a-4afe-499a-8e71-b259ac9ba16a.png)

### Description
Fashion Report is a weekly task you can complete for MGP

Simply 'Present yourself for judging' once a week without any effort and be rewarded with 10,000 MGP

You can attempt to create an outfit for a higher score, additional MGP, and titles

### Automation Information
Fashion Report data is collected when you present yourself for judging

The new high score and new allowances remaining is extracted from game data during judging

### Technical Information
Data is collected both when you interact with 'Masked Rose' and when you are actually presenting yourself for judging. This should keep the data in sync with the game data at all times

Fashion Report status will show as 'Complete' while Fashion Report is unavailable, and 'Incomplete' once it is available or the completion conditions are not met

# Status
![image](https://user-images.githubusercontent.com/9083275/172272662-672e7e59-c790-4502-97d0-116d960e29d4.png)

### Current Status
Allowances Available: Displays how many remaining allowances your currently have
Highest Score: Displays the highest score you have achieved since the last Fashion Report reset

### Report Open
When fashion report is not available, this will display the time remaining until the next Fashion Report
When fashion report is available, this will display Available Now

# Options
![image](https://user-images.githubusercontent.com/9083275/172272783-35095d4f-cbc2-46ac-b6c0-ed7874916d05.png)

### Mark Complete When
Allows you to configure the conditions for sending notifications, the module will notify you until

| Condition | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| Single    | You use any number of your 4 weekly allowances                              |
| All       | You use all of your 4 weekly allowances                                     |
| 80 Plus   | You achieve a high score of 80+, or you use all 4 of your weekly allowances |

### Clickable Link
Notifications from this module can be clicked on to teleport to the Gold Saucer

***Requires the plugin `Teleporter` installed to function***
