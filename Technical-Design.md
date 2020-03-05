## App Overview
A .NET Core 3.1 MVC Web Application to provide the digital service for the previously named Armed Forces Compensation Scheme (AFCS) paper form.
 
### Architecture
< insert pic here >
 
- **.NET Core 3.1 MVC Web App**
- **Redis Cache** - to store the user's progress through the service
- **Notify** - GOV.UK's managed email service, which is used to trigger all email communications

The solution provides a graph data structure to create complex online forms in a configurable way.
This approach was adapted from (https://docs.microsoft.com/en-us/previous-versions/ms379574(v=vs.80)?redirectedfrom=MSDN#datastructures20_5_topic3).
A more detailed breakdown of this structure can be found here: < link to Nath's readmes >