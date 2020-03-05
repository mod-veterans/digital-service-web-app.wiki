### High-level Architecture
![High Level Diagram](https://raw.githubusercontent.com/mod-veterans/digital-service-web-app/master/Documentation/high_level_diagram.png)

### Technical Components
#### .NET Core 3.1 MVC Web App
This repository contains a .NET Core 3.1 MVC Web Application which provides a reusable framework for creating complex digital forms in a configurable way. .NET Core is open-source highly performant and free, and has a huge community backing it.

#### Redis Cache
[Redis](https://docs.cloud.service.gov.uk/deploying_services/redis/) is used to store the user's progress during the completion of the digital form. The lifespan of this cache is configurable, and is currently set to 15 days.

#### Notify
[Notify](https://www.notifications.service.gov.uk/) is a Gov.UK managed Email Provider, which we have integrated with our service to trigger the emails once the user submits the form. Sending emails through Notify is free, and we are able to create branded email templates using the Notify back-office.
Upon submitting the form, the user will receive a confirmation email, letting them know that the MOD have received their request and provide them with a reference number that they can use if they have any queries. A separate email will also be sent to an MOD managed inbox, containing all the contents of the submitted online form. This will then be used as the primary record to facilitate the user’s claim.

#### GOV.UK Design System
A requirement for any GOV.UK digital services is to follow the GDS front-end guidelines, and so we have used the [govuk-frontend](https://github.com/alphagov/govuk-frontend) assets to construct our UI. Furthermore, to support all user groups, no custom JavaScript is used to ensure full functionality in non-JavaScript environments.

#### Identity Provider
One of the key issues we faced during the build of the digital services which require physical signatures verify the individual completing the form. Furthermore, due to the nature of the services we working with (in the MOD), further action had to be taken to restrict members of the Protected Population from being able to complete an online claim, as these individuals are privy to highly sensitive information and are at risk of disclosing this. 

Unfortunately, GOV.UK [Verify](https://www.gov.uk/government/publications/introducing-govuk-verify/introducing-govuk-verify) (managed Identity Provider) is no longer supporting new digital services, and so we are not able to use this service.

**Instead, the following solution has been proposed:** Before being granted access to the service, a user must initially complete a very short digital form requesting some key information which the MOD Veterans team can use to identify the individual and determine whether the individual is a member of the Special Forces community. Once this decision has been reached, the MOD team will be able to Approve/Reject this request through a simple admin interface, and the user will receive an email explaining the action that was taken.

Below is the process flow for this:
<br/>
<br/>
![Approval Diagram](https://raw.githubusercontent.com/mod-veterans/digital-service-web-app/master/Documentation/approval_flow.png)
<br/>
#### Cypress
[Cypress](https://www.cypress.io/) is used for end-to-end testing of UI components and behaviour

### Deployment
This application is containerised using Docker, and is currently hosted in the [GOV.UK PAAS](https://www.cloud.service.gov.uk/) [here](https://mod-veterans-digital-project-dev-docker.london.cloudapps.digital/?form=Afcs).

During development a Jenkins pipeline was configured to facilitate continuous deployment, more information can be found here.