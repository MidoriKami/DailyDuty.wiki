![JumboCactpot](https://user-images.githubusercontent.com/9083275/172274867-2abe52c2-a8d7-49f6-a864-b6b9ea5a023d.png)

### Description
Jumbo Cactpot is a weekly task where you can purchase 3 lottery tickets

These tickets allow you to pick any 4-digit number you wish, and depending on how many numbers are matched at the drawing the following week, you can earn MGP

### Automation Information
Jumbo Cactpot data is collected when you purchase your tickets

If DailyDuty was not installed when you purchased your tickets it will be unable to track your tickets for that week

### Technical Information
While DailyDuty displays the value of the tickets collected, the only information needed to track the status is how many tickets have been purchased

Upon weekly reset the stored tickets will be removed and you will be prompted to purchase new tickets. If you have any pending rewards, you will have to collect your tickets in order to purchase new tickets

_**Due to how the fallback re-sync system works, if you speak to the 'Jumbo Cactpot Broker' before collecting your rewards, last-weeks tickets will get re-logged and the task will be marked as complete**_

_**Speaking to the 'Jumbo Cactpot Broker' after collecting your rewards will re-sync the status back to incomplete**_

# Status
![image](https://user-images.githubusercontent.com/9083275/172274976-2a535f96-2241-44cf-9829-924f730db42a.png)

### Tickets
Displays the value of the currently tracked tickets

### Next Drawing
Displays the time until the next Jumbo Cactpot Ticket Drawing

***Note: Drawing times are different per-region, North America and Europe will have different drawing times for example***

# Options
![image](https://user-images.githubusercontent.com/9083275/172275149-5dd55505-817e-4a6f-9c0f-ef517557cd8a.png)

### Clickable Link
Notifications from this module can be clicked on to teleport to the Gold Saucer

***Requires the plugin `Teleporter` installed to function***
