# We serve such type of users

## 1. [Personal usage](personal_usage)
Territory, flat, house, etc. **owners**      
* Alone persons
* Families
* Companies

### Use cases
#### 1. [User registration](user_registration)
- User will be able to **register account** in our system through google account or with email and phone number + password.
- User can **remove account** from out system.
#### 2. [Smart house kit registration](kit_registration)
- User can **register** device gateways to communicate with our API.
- User can **unregister** devices.
#### 3. [Access control](access_control)
- User can **modify** sensors states, this technology can be used for an access control.
- User can **retrieve** events history.
#### 4. [Notifications](notifications)
- User can **subscribe** for specific events and receive a notification when one of this events happened.
- User can **subscribe** for notification for period of time.
- User can **unsubscribe** from notification for period of time.
___

## 2. [Security systems](security_systems)

**Security systems**, which want to protect their customers

[Roles](https://github.com/iBryukh/services-docs/wiki/Entity-relationship-diagram) provided for security:

   - **Weak observer**
   - **Observer**

### Use cases
#### 1. [Monitoring](monitoring)
- Security can **retrieve** events history.
#### 2. [Notifications](notifications)
- Security can **subscribe** for specific events and receive a notification when one of this events happened.
- Security can **subscribe** for notification for period of time.
- Security can **unsubscribe** from notification for period of time.

# Project estimated technologies

- Spring boot
- PostgreSQL
- Hibernate
- Spring Security
- OAuth2
- ActiveMQ