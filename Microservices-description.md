# Smart House

## Gateway service
`Have to`
- Provide authentication
- Provide request routing

## Log service
`Have to`
- Receive and store logs from services

## Config service
`Contains configurations of`
- Gateway service
- User service
- Authentication service
- Device service
- Notification service

## User service
`Responsible for`
- Containing user information in DB
- Subscribing for notifications by e-mail and SMS **2\***

`User authentication provided by`
- Google account

`or`

- E-mail or Phone number
- Password

`Authorization provided by`
- Role

## Device service
`Responsible for`
- Device registration
- Device information processing and receiving
- Notifications sending **2\***

## Notification service
`Responsible for`
- Sending notifications through email or phone number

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

**1\*** *By delegating to Device service*

**2\*** *By delegating to Notification service*