## App Overview
This repository contains a .NET Core 3.1 MVC Web Application which provides a reusable framework for creating GDS approved digital services. 

Included in this repo are example solutions for:
* Armed Forces Compensation Scheme (AFCS)
* Armed Forces Independence Payment (AFIP)
 
### High-level Architecture
< insert pic here >

### Technical Components
- **.NET Core 3.1 MVC Web App**
- **Redis Cache** - to store the user's progress through the service
- **Notify** - GOV.UK's managed email service, which is used to trigger email communications to the user submitting their claims, and also to a MOD managed inbox

### Deployment
This application is containerised using Docker, and is currently hosted in the GOV.UK PAAS.



The solution provides a graph data structure to create complex online forms in a configurable way.
This approach was adapted from (https://docs.microsoft.com/en-us/previous-versions/ms379574(v=vs.80)?redirectedfrom=MSDN#datastructures20_5_topic3).
A more detailed breakdown of this structure can be found here: < link to Nath's readmes >