![Microservices diagram image](https://github.com/iBryukh/services-docs/blob/master/Microservices-diagram-v4.png)
* Green color = public
* Red color = private
* Green straight line = public connection with the external world
* Red straight line = private connection between services for requests or "subscription triggers" processing
* Orange or Blue intermittent line = private connection between services, which does not depend on user requests.
  * Orange - Configuration
  * Blue - Logging

*Message Queue communication explanation:*
* [PUB] = Publish acess only
* [SUB] = Subscribe access only
* No identifications = Publish and subscribe access