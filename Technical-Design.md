## App Overview
This repository contains a .NET Core 3.1 MVC Web Application which provides a reusable framework for creating GDS approved digital form services. 

Included in this repo are proposed solutions for:
* Armed Forces Compensation Scheme (AFCS)
* Armed Forces Independence Payment (AFIP)
 
### High-level Architecture
![High Level Diagram](https://raw.githubusercontent.com/mod-veterans/digital-service-web-app/master/Documentation/high_level_diagram.png)

##### Technical Components
- **.NET Core 3.1** MVC Web App
- **No JavaScript** - to comply accessibility constraints
- **Redis Cache** - to store the user's progress through the service
- **Notify** - GOV.UK's managed email service, which is used to trigger email communications to the user submitting their claims, and also to a MOD managed inbox
- **GOV.UK Design System** - for all UI components

### Deployment
This application is containerised using Docker, and is currently hosted in the GOV.UK PAAS [here](https://mod-veterans-digital-project-dev-docker.london.cloudapps.digital/?form=Afcs).

During development a Jenkins pipeline was configured to facilitate continuous deployment, more information can be found here.