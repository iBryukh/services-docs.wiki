## Entity Relationship model
![ER diagram](https://github.com/iBryukh/services-docs/blob/master/Entity-Relationship-Diagram-v2.png)

## Relational model
![Relational model](https://github.com/iBryukh/services-docs/blob/master/Relational-model-v1.png)
## Role
### Role types:
0. Name: **Admin**
   - *Mandatory for each device*
   - *Can be more than 1*
   - *Can read information and create\update\remove devices\sensors*
   - *green access level*
1. Name: **Neighbour**
   - *Optional*
   - *Can be more than 1*
   - *Can change sensors state, e.g. open the door, turn off light, etc.*
   - *blue access level*
2. Name: **Observer**
   - *Optional*
   - *Can be more than 1*
   - *Can read event history*
   - *white acces level*
3. Name: **Weak observer**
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
