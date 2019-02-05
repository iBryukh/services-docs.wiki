![ER diagram](https://github.com/iBryukh/services-docs/blob/master/Entity-relationship-diagram-v1.png)
## Role
### Role types:
1. Name: **Admin**, Access level: **high**
   - *Mandatory for each device*
   - *Can be more than 1*
   - *Can read information and create\update\remove devices\sensors*
2. Name: **User**, Access level: **medium** *Can edit states of sensors\devices*
   - *Optional*
   - *Can be more than 1*
   - *Can read information, update devices\sensors states. E.g. open the door.*
3. Name: **Guest**, Access level: **low**
   - *Optional*
   - *Can be more than 1*
   - *Can read information*
## Notification 
Departure time - time when notification should be sent.
