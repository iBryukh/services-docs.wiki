![ER diagram](https://github.com/iBryukh/services-docs/blob/master/Entity-relationship-diagram-v1.png)
## Role
### Role types:
1. Name: **Admin**, Access level: **red**
   - *Mandatory for each device*
   - *Can be more than 1*
   - *Can read information and create\update\remove devices\sensors*
   - *green access level*
2. Name: **Neighbour**, Access level: **green**
   - *Optional*
   - *Can be more than 1*
   - *Can change sensors state, e.g. open the door, turn off light, etc.*
   - *blue access level*
3. Name: **Observer**, Access level: **blue**
   - *Optional*
   - *Can be more than 1*
   - *Can read event history*
   - *white acces level*
4. Name: **Weak observer**, Access level: **white**
   - *Optional*
   - *Can be more than 1*
   - *Notification access only*
## Notification 
Departure time - time when notification should be sent.

## User
- **name** length no more than 255 characters
- **password** minimum 6 character

## Device
- **name** length no more than 255 characters

## Notification
### Templates
### Channels

## Log
