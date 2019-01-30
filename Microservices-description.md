# Smart House

## Gateway service
`Responsible for`
- Authentication
- Logging
- Tracing

## Config service
`Contains`
- Services for cofigurations

## Util service
`Contains`
- Parent pom
- Transfer objects

## Authentication service
`Responsible for`
- Receiving and saving credentials from Gateway
- Can be asked about user credentials from user or device service

## User service
`From user service user can`
- Get an access into profile
- Change devices states
- Add new device
- Subscribe for notifications by e-mail and sms

`This service responsible for`
- User authorization
- Device state changing
- Device registration
  
*All requests connected with devices user service will delegate to **Device service***

`User entity has`

- Id
- Name
- E-mail or Phone number
 
`or`
- Specific information about google account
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

`Also we will use for UI`
- User Name

## Device service
`Responsible for`
- Device registration
- Writing devices data in MQ

## Notification service
`This service`
- Wait for and "important" information from Device service MQ and whether it got a notification, service have to send it to users by email or sms\messengers, which subscribed for notifications. 

`Maybe, but not yet`
- This service will write information in MQ for applications, which could subscribe for updates and make some notifications to users.

`Questions`

- *Could we make notifications for applications?*

`Have to think about`

- Databases models for concrete subject area
- Concrete specification and application scenario