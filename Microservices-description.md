# Smart House

## Gateway service
`Responsible for`
- Authentication
- Logging
- Tracing

## Config service
`Contains configurations of`
- Gateway service
- User service
- Authentication service
- Device service
- Notification service

## Util service
Passive service, will not interact wit another services.

It is container for `Data Transfer Objects` and parent `pom.xml`. 

`Contains Transfer objects for`
- User service
- Device service

`Contains parent pom for`
- User service
- Authentication service
- Device service
- Notification service
- Gateway service

## Authentication service
`Responsible for`
- Receiving and containing credentials from Gateway
- Can be asked about user credentials from user or device service by REST API to verify authentication or authorization correctness.

## User service
`Responsible for`
- Containing user information in DB
- Registering new devices **1\***
- Devices states changing **1\***
- Subscribing for notifications by e-mail and sms **2\***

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
- Device information receiving 
- Notifications sending **2\***

## Notification service
`Responsible for`
- Notification sending

`Notification has`

- Type
- Template
- Chanel


## Additional information

`Questions`
- Who is responsible for subject area concretization?
- Who is responsible for providing application scenario?

**1\*** *By delegating to Device service*

**2\*** *By delegating to Notification service*