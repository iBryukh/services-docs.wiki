# Smart House

## Gateway service
`Responsible for`
- Authentication
- Request routing

## Log service
- Receive and store logs from services

## Config service
`Contains configurations of`
- Gateway service
- User service
- Authentication service
- Device service
- Notification service

## Util service
Passive service, will not interact with other services.

It is a container for `Data Transfer Objects` and parent `pom.xml`. 

`Model for`
- User service
- Device service

`Contains parent pom for`
- User service
- Log service
- Device service
- Notification service
- Gateway service

## User service
`Responsible for`
- Containing user information in DB
- Subscribing for notifications by e-mail and SMS **2\***

`User entity has`

- Id
- Name
- E-mail or Phone number `or` Specific information about google account
- Password
- Role (list of roles) :
  - Device ID
  - Role
    
    `Role values`
    - Admin (Mandatory, can be more than 1, God, can remove\add sensors or devices)
    - Family member (Can change states of sensors\devices)
    - Observer (Read-only access, e.g. for security)

`Authentication provided by`
- Google account

`or`

- E-mail or Phone number
- Password

`Authorization provided by`
- Role

`For notifications we can use`
- Phone number
- E-mail

## Device service
`Responsible for`
- Device registration
- Device information processing and receiving
- Notifications sending **2\***

## Notification service
`Responsible for`
- Notification sending notifications

`Notification has`

- Type
- Template
- Chanel


## Additional information

**1\*** *By delegating to Device service*

**2\*** *By delegating to Notification service*